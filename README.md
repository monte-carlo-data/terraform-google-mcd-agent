# Monte Carlo GCP Agent Module

This module deploys Monte Carlo's [containerized agent](https://hub.docker.com/r/montecarlodata/agent) on GCP
Cloud Run, along with storage, roles and service accounts.

See [here](https://docs.getmontecarlo.com/docs/platform-architecture) for architecture details and alternative
deployment options.

## Prerequisites

- [Terraform](https://developer.hashicorp.com/terraform/downloads) (>= 1.3)
- [gcloud CLI](https://cloud.google.com/sdk/docs/install).
  [Authentication reference](https://registry.terraform.io/providers/hashicorp/google/latest/docs/guides/provider_reference#authentication)

## Usage

Basic usage of this module:

```
module "apollo" {
  source = "monte-carlo-data/mcd-agent/google"

  # Required variables
  generate_key      = true
  project_id        = "<GCP PROJECT>"
}

output "uri" {
  value       = module.apollo.mcd_agent_uri
  description = "The URL for the agent."
}

output "key" {
  value       = module.apollo.mcd_agent_invoker_key
  description = "The Key file for Monte Carlo to invoke the agent."
  sensitive   = true
}
```

After which you must register your agent with Monte Carlo. See
[here](https://docs.getmontecarlo.com/docs/create-and-register-a-gcp-agent) for more details, options, and
documentation.

Note that setting `generate_key = true` will persist a key in the remote state used by Terraform. Please take
appropriate measures to protect your remote state.

This module also activates the Cloud Run API in the project you specified. This resource (API) is not deactivated on
destroy.

## Inputs

| Name                  | Description                                                                                                                                                                                                                                                                                                                                                                                                                   | Type         | Default                              |
|-----------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------|--------------------------------------|
| project_id            | The GCP project ID to deploy the agent into.                                                                                                                                                                                                                                                                                                                                                                                  | string       | N/A                                  |
| location              | The GCP location (region) to deploy the agent into.                                                                                                                                                                                                                                                                                                                                                                           | string       | us-east4                             |
| image                 | The image for the agent.                                                                                                                                                                                                                                                                                                                                                                                                      | string       | montecarlodata/agent:latest-cloudrun |
| remote_upgradable     | Allow the agent image to be remotely upgraded by  Monte Carlo. Note that this sets a lifecycle to ignore any  changes in Terraform to the image used after the initial  deployment. If not set to 'true' you will be responsible for  upgrading the image (e.g. specifying a new tag) for any bug  fixes and improvements. Changing this value after initial deployment will replace your agent and require (re)registration. | bool         | true                                 |
| generate_key          | Whether to generate a key for Monte Carlo to invoke the agent via Terraform. Note that this will persist a key in the remote state used by Terraform. Please take appropriate measures to protect your remote state. If not set to 'true' you will need to create a JSON key via another mechanism (e.g. GCP console) before registration.                                                                                    | bool         | N/A                                  |
| ingress               | Ingress setting for the CloudRun service, one of: INGRESS_TRAFFIC_ALL, INGRESS_TRAFFIC_INTERNAL_ONLY, INGRESS_TRAFFIC_INTERNAL_LOAD_BALANCER.                                                                                                                                                                                                                                                                                 | string       | INGRESS_TRAFFIC_ALL                  |
| custom_audiences      | List of custom audiences used by the Cloud Run Service for authentication, for example: "https://example.loadbalancer.com". For more information check the [documentation](https://cloud.google.com/run/docs/configuring/custom-audiences).                                                                                                                                                                                   | list(string) | N/A                                  |
| additional_env_vars   | Additional environment variables to set on the agent, as a map of name to value. Advanced/optional; used to enable optional agent features.                                                                                                                                                                                                                                                                                 | map(string)  | {}                                   |
| deletion_protection   | Whether to enable deletion protection for the Cloud Run Service or not.                                                                                                                                                                                                                                                                                                                                                       | bool         | false                                |
| force_destroy_storage | Whether `terraform destroy` deletes the agent storage bucket even when it still holds objects, which it does once the agent has collected. Must be applied before the destroy; see [Uninstalling](#uninstalling).                                                                                                                                                                                                             | bool         | false                                |
| vpc_access            | [VPC Access](https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/cloud_run_v2_service#nested_template_vpc_access) configuration, supports `egress`, `connector` and `network_interfaces` attributes, where `network_interfaces` supports `network` and `subnetwork`. You can find an example in `examples/agent_vpc`.                                                                         | object       | N/A                                  |

## Outputs

| Name                  | Description                                                                          |
|-----------------------|--------------------------------------------------------------------------------------|
| mcd_agent_name        | The name of the agent Cloud Run service.                                             |
| mcd_agent_uri         | The URL for the agent service. To be used in registering.                            |
| mcd_agent_storage     | The GCS bucket for the agent.                                                        |
| mcd_agent_invoker_sa  | The email of the invoker service account for the agent.                              |
| mcd_agent_invoker_key | The Key file for Monte Carlo to invoke the agent service. To be used in registering. |

## Uninstalling

The agent writes collection results to its GCS bucket, so once it has collected, the bucket is not empty and
`terraform destroy` fails on it with "Error trying to delete bucket ... without `force_destroy` set to true", after
deleting most of the other resources. `terraform destroy` reads `force_destroy` from the Terraform state, so the setting
must be applied before the destroy runs; setting it in the same run as the destroy has no effect.

**Before running `terraform destroy`:**

1. Set `force_destroy_storage = true` on the module and run `terraform apply`. The plan shows an in-place update of
   `force_destroy` on the bucket, which changes no bucket settings (plus any other changes already pending in your
   configuration).
2. Run `terraform destroy`. This deletes the bucket and the objects in it.

**After a `terraform destroy` that already failed on the bucket**, do not run a plain `terraform apply`: the state now
holds little more than the bucket, so it would recreate the Cloud Run service, service accounts, roles and (with
`generate_key`) a new invoker key. Either:

- Empty the bucket (e.g. `gcloud storage rm --recursive 'gs://<bucket>/**'`, where `<bucket>` is the bucket named in
  the destroy error, also shown by `terraform state show` on the bucket resource) and run `terraform destroy` again.
  The command exits with an error if the bucket is already empty ("matched no objects"), which is safe to ignore.
- Or set `force_destroy_storage = true`, apply it to the bucket only with `terraform apply -target='<address>'`, and
  run `terraform destroy` again. Take `<address>` from
  `terraform state list | grep google_storage_bucket.mcd_agent_store`; for a top-level module block named `apollo` it is
  `module.apollo.google_storage_bucket.mcd_agent_store`.

Deleted objects, and the bucket itself, are kept as soft-deleted for the bucket's soft delete retention period (7 days
by default in GCS, unless your project or organization sets another policy) and are billed for storage until it ends.

## Releases and Development

The README and sample agent in the `examples/agent` directory is a good starting point to familiarize
yourself with using the agent. These [docs](https://cloud.google.com/docs/terraform) are also helpful to learn about
provisioning resources in GCP.

Note that all Terraform files must conform to the standards of `terraform fmt` and
the [standard module structure](https://developer.hashicorp.com/terraform/language/modules/develop).
CircleCI will sanity check formatting and for valid tf config files.
It is also recommended you use Terraform Cloud as a backend.
Otherwise, as normal, please follow Monte Carlo's code guidelines during development and review.

When ready to release simply add a new version tag, e.g. v0.0.42, and push that tag to GitHub.
See additional
details [here](https://developer.hashicorp.com/terraform/registry/modules/publish#releasing-new-versions).

## License

See [LICENSE](https://github.com/monte-carlo-data/terraform-google-mcd-agent/blob/main/LICENSE) for more information.

## Security

See [SECURITY](https://github.com/monte-carlo-data/terraform-google-mcd-agent/blob/main/SECURITY.md) for more information.