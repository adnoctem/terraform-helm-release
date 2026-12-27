# Upgrading `terraform-helm-release`

This module requires Terraform or OpenTofu `>= 1.11` and `hashicorp/helm ~> 3.3`.

## Before you upgrade

1. Back up the state of the root configuration that calls the module.
2. Commit its `.terraform.lock.hcl`. A child module's lock file does not constrain the root.
3. Change the module version in the root configuration.
4. Run `terraform init -upgrade` or `tofu init -upgrade`.
5. Run `terraform plan` or `tofu plan`. Review the plan and the lock file changes before applying anything.

Check property names against the [documented inputs](../README.md#inputs). Terraform can silently discard
unknown properties when converting a value to an object.

If you use v1, rebind the embedded provider **before** changing the module version.
This migration has not been rehearsed with an existing release or tested on a live cluster.
Rehearse the full transition on a disposable cluster first.

## From v1 to v2

The old `terraform-helm-releases` Git module managed a map of releases. The singular
`terraform-helm-release` module manages one release per call. The original `v1.0.0` tag remains available.
Back up state and inspect the release addresses with `terraform state list`. Record each release's
cluster, name and namespace. Changing the source URL alone cannot move resources.

### 1. Rebind the embedded provider

Keep the Helm provider on its existing v2 version throughout this step. Never remove the embedded
provider while state depends on it. Do not destroy releases to resolve a missing provider configuration.

1. Make a transitional copy of v1. Keep the module call, release addresses and embedded Helm provider intact.
2. Configure Helm in the calling root for the same cluster. In the copy, declare
   `configuration_aliases = [helm.migration]` in the Helm provider requirement.
3. Pass the caller's Helm configuration to the module with `providers = { helm.migration = helm }`.
   Set `provider = helm.migration` on the existing release resource.
4. Review the plan. Stop if it would replace or uninstall a release. Apply the reviewed plan to record
   the caller's provider association. Verify that state no longer depends on the embedded configuration.
5. Remove the embedded configuration and switch to the unaliased caller provider. Remove the temporary
   alias and its mapping. Check the plan again before upgrading the provider.

### 2. Change the provider and module interface

Review the [Helm provider v3 migration guide](https://registry.terraform.io/providers/hashicorp/helm/latest/docs/guides/v3-upgrade-guide)
separately. Check the plan for provider-driven updates before applying the module migration.

| v1                                                                    | v2                                                                                                            |
| --------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| Engine `~> 1.10`                                                      | `>= 1.11`                                                                                                     |
| `hashicorp/helm >= 2.9, < 3.0`                                        | `hashicorp/helm ~> 3.3`                                                                                       |
| Embedded `hashicorp/kubernetes ~> 2.0`                                | The wrapper no longer needs this provider. Keep it for other users in the root.                               |
| `cluster_host`, `cluster_certificate_authority_data`, `cluster_token` | Configure Helm in the root. Use `kubernetes = { ... }` in place of the nested block and preserve CA decoding. |
| `releases` map                                                        | Use one module call per entry or `for_each` on the call. Set `name` explicitly if it came from the key.       |
| Per-release `version`                                                 | `chart_version`                                                                                               |
| `depends`                                                             | Module `depends_on` or direct references                                                                      |
| `postrender` collection                                               | One object with `binary_path` and optional `args`                                                             |
| Nested `set` and `set_sensitive` blocks                               | Lists of objects                                                                                              |
| Omitted `wait` defaulted to false                                     | Set `wait = false` to preserve that behavior. Null delegates to the provider.                                 |
| `releases` output repeated the resource map under each key            | Read the [individual outputs](../README.md#outputs) from each call.                                           |

### 3. Check release values

v2.0.0 introduced `default_values`, `values_object` and mapped `service_accounts`. Existing raw YAML
keeps its order. Review [value precedence](../README.md#configuration) before moving settings between layers.
Explicit null collections become empty. Check numeric options, name syntax, override types and duplicate
exact paths across `set*` collections. Write-only values require a positive `set_wo_revision`.

Enabled calls require both `name` and `chart`. Only omit them when `create = false`, which plans removal
of an existing release.

### 4. Move each release and review the plan

Use one caller-side move per existing release. For example, move the old `web` entry to a call named `web`.

```hcl
moved {
  from = module.releases.helm_release.current["web"]
  to   = module.web.helm_release.current[0]
}
```

Substitute the addresses from your state. With `for_each` on the new module call, include its key,
for example `module.releases["web"].helm_release.current[0]`. The module cannot infer your old release keys.

Expect a move for each release. Keep its Helm name and namespace unchanged. Stop if the plan shows
replacement, an uninstall or a second installation. Review any chart or values updates separately.
