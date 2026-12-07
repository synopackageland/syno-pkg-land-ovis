# Agent instructions

- Start with `synopkgland skill show orchestrator`; find task-specific guidance with `synopkgland skill list` and `synopkgland skill path`.
- Read this App's `README.md` for its layout and commands; use installed SDK contracts, preserve lockfile pins and use `pnpm install --frozen-lockfile` once a lockfile exists.
- Ask once whether tests should be none, local/non-AI, or optional AI too; honor the answer throughout the task and read `synopkgland skill show testing` before extending tests.
- Never connect to or change a NAS without explicit task authorization; run NAS/AI tests or publish only when authorized.

## Compose

Read `synopkgland skill show compose` before changing containers, mounts, networking or gateway integration.

## Upstream fork

Read `synopkgland skill show upstream-fork` before changing the wrapper; keep wrapper files and secrets inside `synology/`.

## App launch

Read this App's `README.md` and the launch-mode guidance in `synopkgland skill show portal` before changing its launcher.
