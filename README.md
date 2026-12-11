# stack-config2

Configuration of **customer-x**'s web app `portal`: one `prd` in Sweden Central, zone redundant, private and with a staging slot. In the talk this is `customer-x-config`.

This repository is the **what**. The **how** is [stack-code](https://github.com/patrick-de-kruijf/stack-code),
the central code of the platform team, which this repository deploys at a pinned version:

```
stack-config2/
├─ prd/webapp.tfvars
└─ .github/workflows/
   ├─ deploy.yaml      # parameters and a pinned version
   └─ validate.yaml    # schema check of the values
```

## Change something

| You want | You change |
| --- | --- |
| a bigger SKU, more instances, another region, a switch on, a new owner tag | a value in `prd/webapp.tfvars` (pull request, review, merge) |
| a new environment | a new `<environment>/webapp.tfvars` and a job in `deploy.yaml` |
| the platform code | nothing here: ask the platform team, or upgrade |

## Upgrade

The version is pinned in `.github/workflows/deploy.yaml`, after the `@` and in `stack_version`.
Upgrading is one change: bump the ref, plan, read, apply. Read the release notes of the
versions you skip, and the upgrade guide when the major version changes.

## One-time setup

Secrets `AZURE_CLIENT_ID`, `AZURE_TENANT_ID`, `AZURE_SUBSCRIPTION_ID`; variables
`TFSTATE_RESOURCE_GROUP`, `TFSTATE_STORAGE_ACCOUNT`, `TFSTATE_CONTAINER`; GitHub environments
named like the folders (add required reviewers to `prd`). See the setup notes in stack-code.
