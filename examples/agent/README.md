# Agent Sample

This example deploys a Monte Carlo Agent with remote upgrades and key generation enabled.

Note that this will persist a key in the remote state used by Terraform. Please take appropriate measures to protect
your remote state.

## Prerequisites

See the Prerequisites subsection in the module.

## Usage

To provision this example and access (test) the agent locally:

```
make exec
```

Note that is convenience command auto-approves the plan, actives the SA, and executes a test request. To review
interactively please use `terraform plan + apply` instead.

See [here](https://github.com/monte-carlo-data/apollo-agent) for agent usage and docs. You should be able to use any
endpoint as documented.

And don't forget to delete any resources when you're done (e.g. `terraform destroy` and revoking the SA locally).

If the agent has collected anything, its storage bucket is not empty and `terraform destroy` fails on it; see
[Uninstalling](../../README.md#uninstalling) in the module README.

## Addendum

During development, you might want configure Terraform Cloud as the backend. To do so you can add the following snippet:

```
terraform {
  cloud {
    organization = "<org>"

    workspaces {
      name = "<workspace>"
    }
  }
}
```

This also requires you to execute `terraform login` before initializing. You will also either have to update the
working directory to include the agent module or set the execution mode to "Local".