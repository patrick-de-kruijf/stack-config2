# AGENTS.md: stack-config2

This is a **configuration repository**. It holds the values of customer-x (`portal`). The code that turns
these values into Azure resources lives in
[stack-code](https://github.com/patrick-de-kruijf/stack-code) and is owned by the platform team.

## How we work

- This repository holds values only. There are no `.tf` files, no resources and no providers here.
- One values file per environment: `<environment>/webapp.tfvars`.
- The deploy workflow pins a version of the platform code. Pin a tag, never `main`.
- A pull request here is reviewed by a person who does not need to know Terraform.

## You may

- Change values: workload, region, `app_sku`, the instance count, address space, tags, switches.
- Add an environment: copy a values file, change the values, add a job to `.github/workflows/deploy.yaml`.
- Turn a switch on (`enable_*`) that the pinned version supports. Check the release notes of that version.
- Upgrade: bump the version **in both places of every job**, read the plan, read the release notes
  (`CHANGELOG.md` in stack-code) and, for a new major version, the upgrade guide.

## You may not

- Add resources, modules, providers or `.tf` files.
- Point the pipeline at a branch, or at a version you have not read the release notes of.
- Copy code or pipeline logic from stack-code into this repository.
- Approve or apply a plan that destroys resources without asking the platform team.

## Before you finish

- Every attribute you used exists in the schema of the pinned version (`validate` workflow).
- The plan shows only the changes you meant to make.
- If you need something the stack cannot do: ask the platform team for a switch. Do not fork.
