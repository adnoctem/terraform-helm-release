# `terraform-helm-release` Architecture

One enabled call manages one Helm release. The module call identifies its Terraform address.
Helm identifies the release by name and namespace in the selected cluster.

## Coverage

This section describes what the module owns, and the [generated schema report](SCHEMA.md) lists the provider fields.

### Managed resources

| Resource       | Where | Purpose                                                          |
| -------------- | ----- | ---------------------------------------------------------------- |
| `helm_release` | Root  | Install a chart and manage upgrades and removal of that release. |

### Left out

- The caller configures cluster authentication and provider aliases so each release can use the appropriate cluster.
- The chart controls its Kubernetes objects. The module does not manage existing service accounts separately because they already have an owner.
- Cloud IAM, federation and identity associations require cloud-specific providers. Callers pass the resulting account names, annotations or pod labels to Helm.

## Chart version

Terraform reserves `version` for the module version. The wrapper passes `chart_version` to the Helm resource's
`version` argument. The generated report marks it as omitted even though the mapping is present.
