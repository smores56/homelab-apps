# AGENTS.md

Guidance for agents working in `homelab-apps`. This repository is the agent's
deploy path into the `apps` tenant on `smortress`: a change here merges without
human review and is what the tenant runs.

## What may live here

- `apps/<name>/app.toml` — one typed definition per app.
- `secrets/apps.json` — the tenant SOPS file, values encrypted.
- `README.md`, `AGENTS.md`, and `.github/`-owned files (which need a human).

Never add a Quadlet, unit file, script, compose file, or manifest of any kind.
Nothing here is executed by the host; the platform renders definitions into
rootless Podman units.

## Classification

An app or secret change is a tenant change: no SDLC funnel, no worktree. Push a
branch, let `apps-schema` pass, enable auto-merge, and let it land — the merge is
the rollout record. A change to `.github/**` or `CODEOWNERS` is a platform
change, needs `@smores56`, and should not be attempted autonomously.

## The vocabulary is closed

`image`, `port`, `egress`, `quota`, `secrets`, `env`. Unknown keys are errors,
at every level, and so are host paths, extra mounts, devices, capabilities,
privileged mode, sockets, custom or host networks, published ports, users and
SELinux options. There is no field to widen containment, and adding one is a
`homelab-platform` change.

- `image` must be a repository path with a tag (`repo:tag`). Every tag floats:
  the host labels the unit `AutoUpdate=registry`, so podman pulls a moved tag
  within five minutes, restarts only that app, and rolls back the previous image
  when the new one does not start. A digest is refused.
- `port` is the container's own port; the platform assigns a loopback port and a
  Serve path `/apps/<name>`. An app that cannot run under a subpath is not
  deployable yet.
- `egress = "internet"` gets pasta networking behind the tenant's deny-first
  nftables table; `egress = "none"` gets the internal, routeless network.
- `secrets` may name only entries under its own `apps.<name>` section of
  `secrets/apps.json`.

## Adding an app

1. `mkdir apps/<name>` and write `app.toml`. Lower-case letters, digits and
   hyphens; the name becomes the Serve path, the data directory `/srv/apps/<name>`
   and the unit name.
2. Give it a `quota` if it stores data. It writes only under `/data`, which is
   that directory, mounted `:Z` into its own SELinux MCS pair.
3. Run the same check CI runs before pushing:

   ```sh
   python3 ../../homelab-platform/main/scripts/apps-schema.py render \
     --root . --secrets secrets/apps.json --out /tmp/apps-render
   ```

4. Push a branch, open a PR, and enable auto-merge. The PR rule forbids a direct
   push to `main`, and an app-only PR merges itself once `apps-schema` is green.
   From an agent sandbox, `scripts/agent-tenant-pr-probe.sh --merge` in
   `homelab-platform` does the same with the `GH_TOKEN` the sandbox already
   holds.

## Secrets

Edit `secrets/apps.json` with `sops` over the recipients in `.sops.yaml`; if you hold
no identity, ask the operator for the ciphertext rather than inventing one. The
file stays encrypted at every step, including in CI.

`.sops.yaml` is generated from the canonical policy in `homelab-platform`:

```sh
python3 ../../homelab-platform/main/scripts/sops-policy.py render \
  --profile apps --out .sops.yaml
```

The keyless recipient check runs from the pinned platform checkout. Do not
vendor a checker here: a copy an agent could edit would agree with whatever it
checked.

## When a check fails

`apps-schema` prints `apps/<name>/app.toml: <problem>`. Fix the definition; do
not edit the workflow, the schema in `homelab-platform`, or `CODEOWNERS`.
