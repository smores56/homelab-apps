# homelab-apps

Typed application definitions for the `apps` tenant on `smortress`. The same
repository is the one place an agent may merge without a human: containment is
structural, not reviewed.

This repository contains no Quadlets, unit files, scripts, or anything else
smortress executes. It contains `apps/<name>/app.toml` and, when an app needs
secrets, `secrets/apps.json`.

## A definition

```toml
image = "docker.io/traefik/whoami:latest"          # a tag, and it floats
port = 80                                          # the container's port
egress = "none"                                    # or "internet"
quota = "1G"                                       # optional, 50G ceiling
secrets = ["db-password"]                          # optional, own section only
env = { TZ = "UTC" }                               # optional
```

That is the whole vocabulary. The closed key set and every refusal it implies —
host paths, mounts, devices, capabilities, sockets, custom networks, published
ports, users, SELinux options, unknown keys — are stated once in `AGENTS.md`.
Changing what an app may do is a `homelab-platform` change: the schema, the
renderer, the network policy and the tenant account all live there.

## The check

`apps-schema` runs `scripts/apps-schema.py` from `homelab-platform` at the SHA
pinned in `.github/workflows/ci.yml`, never a vendored copy: a copy an agent
could edit would make the check agree with whatever it checked. Both
repositories are public, so the checkout is anonymous: the workflow holds no
secret, and a PR that edits it has nothing to exfiltrate.

The validator reads `secrets/apps.json` still encrypted — SOPS encrypts values only,
so key names are what it checks and no identity is needed in CI.

The check renders rather than only validating: the host renders before it
applies, so a tree that validates but cannot render must fail in CI, not on
smortress with the previous revision still running. The host re-runs the same
validator from its own image against the fetched commit before rendering, every
five minutes.

## Secrets

`secrets/apps.json` is a SOPS file over the platform recipients in `.sops.yaml`:
the operator key, the shared machine identity and the three YubiKeys. Values are
encrypted; only the structure is plaintext.

```json
{ "apps": { "smoke": { "db-password": "…" } } }
```

A definition may reference only secrets declared under its own `apps.<name>`
section. The deploy creates each referenced value as a Podman secret in the
tenant, named `app-<name>-<secret>`.

## Merging

`main` requires a PR, the `apps-schema` check and code-owner review where
`CODEOWNERS` names an owner — which is only `.github/**`, `CODEOWNERS` itself and
`.sops.yaml`, the file that decides who can decrypt the tenant's secrets. An
app-only PR therefore needs no human approval and auto-merges once the check
passes; a PR that edits the check or the recipient list cannot.

Signed commits are not required: the agent merges unattended, so a signature
would attest to a key on the machine, not to human approval. The agent's path is
a branch push, a PR and squash auto-merge from the `smores56-agent` machine user
or a sandbox's `GH_TOKEN`: platform `docs/apps-tenant.md` records the measured
run, and `scripts/agent-tenant-pr-probe.sh --merge` repeats it. The broker's
GitHub App was retired on 2026-11-22, so no `pull_requests: write` grant is
involved.
