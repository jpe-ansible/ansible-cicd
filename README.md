# ansible-cicd

Deploys the services that build and test our code. This repository holds the playbooks, a thin inventory and our values. The roles come from collections.

## What it deploys

| App | Role | Tag |
| --- | --- | --- |
| GitHub Actions runners | `jacobpevans.ci.github_runner` | `github_runner` |
| Runner scale sets on Kubernetes | `jacobpevans.ci.github_runner_arc` | `github_runner` |
| Package caches: apt, downloads, PyPI, npm | `jacobpevans.ci.apt_cacher_ng`, `raw_cache`, `devpi_server`, `verdaccio_cache` | `package_caches` |
| Nexus Repository Community Edition | `cloudkrafter.nexus.nexus_oss` | `nexus` |
| Image registry, a read-only cache | `jacobpevans.ci.zot_registry` | `registry` |
| OpenTofu command-line tools, on one host | `jacobpevans.ci.opentofu_cli` | `opentofu_cli` |
| Git mirror of our repositories, and the gate that checks a commit before it is published | `jacobpevans.ci.git_mirror` | `git_mirror` |

Three tags act only when a run names them:

- `runner_prune_now` prunes the data of Docker.
- `runner_remove_containers` removes runner containers.
- `runner_container_audit` lists them.

## Layout

- `playbooks/site.yml`: every play of the group. One app: `--tags <tag>`.
- `playbooks/upgrade.yml`: upgrades the packages of our guests one after another and stops at the first that fails.
- `playbooks/pr-reconcile-dispatch.yml`: starts the workflow that reconciles pull requests. Its header lists the variables it reads.
  GitHub can delay or drop runs of a workflow's own `schedule`
  [at times of high load](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#schedule).
- `playbooks/tasks/`: gives the hosts the settings that an app needs, and no others.
- `inventory/`: which guests belong here, and our values in `group_vars/` and `host_vars/`. The loader comes from `homelab-contracts`.
- `requirements.yml`: the collections, one role and their versions.

## Installation

Install the pinned collections and the role in the Nix development shell:

```sh
nix develop --command ansible-galaxy collection install -r requirements.yml -p .ansible/collections
nix develop --command ansible-galaxy role install -r requirements.yml
```

## Usage

Semaphore runs this repository with one template per app, for example `cicd-github-runner`. For a dry run, start the template with `--check --diff`.

A run reads these environment variables:

- `OPENBAO_APPROLE_GITHUB_RUNNER_ROLE_ID` and `_SECRET_ID`
- `OPENBAO_APPROLE_GIT_GATE_ROLE_ID` and `_SECRET_ID`
- `APPS_VAULT_ROLE_ID` and `APPS_VAULT_SECRET_ID` for Nexus administration
- `GITHUB_RUNNER_ENTERPRISE_NAME`
- `GITHUB_RUNNER_REVIEW_ORGS`, `GITHUB_RUNNER_EXTRA_ORGS` and `OPENBAO_GITHUB_RUNNER_REGISTER_OWNERS`, each only if such pools exist
- `PROXMOX_SUBDOMAIN`, `PROXMOX_SSH_KEY_PATH`, `TOFU_INVENTORY_PATH`, `TOFU_INVENTORY_S3_URI`

## Change it

Open a pull request against `main`. A change to a role belongs in its collection, a change to a value belongs here.

## Validate

```sh
nix develop --command env TOFU_INVENTORY_PATH="$PWD/tests/fixtures/inventory.json" ansible-playbook tests/verify_inventory.yml
nix develop --command pre-commit run --all-files
```
