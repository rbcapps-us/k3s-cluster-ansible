# Role: replicator

Install Mittwald Kubernetes Replicator as release `kubernetes-replicator` in
`default`. It synchronizes Secrets, ConfigMaps, ServiceAccounts, Roles, and
RoleBindings across namespaces. See [defaults](defaults/main.yml) and
[argument specifications](meta/argument_specs.yml).

## Inputs and requirements

| Variable | Type | Default | Purpose |
| --- | --- | --- | --- |
| `install_mittwald_kubernetes_replicator` | bool | `true` | When false, uninstall Kubernetes Replicator if it was preiously installed. |
| `mittwald_kubernetes_replicator_helm_chart_version` | str | (see defaults/main.yml) | Replicator chart version. |
| `mittwald_kubernetes_replicator_helm_extra_args` | list of str | (see defaults/main.yml) | Arguments passed to Helm. |

The role reads `kube_api_user` from [init](../init/README.md), and runs once as
that user with privilege escalation. The selected host needs Helm, `kubectl`,
`jq`, cluster credentials, and access to `https://helm.mittwald.de`.

## Security

Replicator's cluster-wide permissions allow it to write supported resources
across namespaces. This role configures the `default` namespace as a trusted
push source so the Cert-Manager role can distribute its public CA Secret. Anyone
who can create objects in `default` can use push annotations to write supported
resources into other namespaces; restrict write access to this namespace. Add
other trusted source namespaces only when needed. See the upstream
[security model](https://github.com/mittwald/kubernetes-replicator#security-model).

## Example

```yaml
- name: Install Kubernetes Replicator
  ansible.builtin.include_role:
    name: rbcapps_us.k3s_cluster_ansible.replicator
```