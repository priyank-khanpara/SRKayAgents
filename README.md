# SRKay Agent - public update channel

This repo is ONLY a public, no-login file drop for the SRKay Agent's self-update check - nothing else lives here.
Every installed agent (1.3.0 and newer) periodically checks `publish/<env>/<platform>/version.txt`
here (`<env>` = `local`, `dev`, `qa` or `prod`, the environment the agent was built for); if it's newer than its own version, it downloads `publish/<env>/<platform>/SRKayAgent[.exe]`, verifies it against
the publisher's signing key (`publish/<env>/<platform>/SRKayAgent[.exe].sig`), and only then replaces itself - silently,
no questions. A tampered or substituted file here is rejected by that signature check, so this repo itself never
needs to be trusted or kept secret.

## Layout
```
publish/
  local/  win-x64 | osx-arm64 | osx-x64 /  version.txt, SRKayAgent[.exe], SRKayAgent[.exe].sig   -> talks to http://localhost:5050
  dev/    ...same...                                                                            -> talks to the dev ms
  qa/     ...same...                                                                            -> talks to the qa ms
  prod/   ...same...                                                                            -> talks to the production ms
  win-x64 | osx-arm64 | osx-x64 /   (flat, legacy)  only for agents installed before 1.3.0 - they keep checking these; do not delete
```
Each environment is released and versioned on its own, so a dev agent is never updated with a qa or prod build.

## Releasing a new version
Build + sign with `../preoff_agent/build/release.sh --env <local|dev|qa|prod>` (it writes straight into `publish/<env>/<platform>/` here and never
commits or pushes), then review the three changed files per platform in VS Code and push - that's the whole release.
The employee is asked for their work e-mail only once, on first run; updates reuse the stored identity silently.
