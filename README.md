# SRKay Agent - public update channel

This repo is ONLY a public, no-login file drop for the SRKay Agent's self-update check - nothing else lives here.
Every installed agent (starting from the 1.0.0 updater stub) periodically checks `publish/<platform>/version.txt`
here; if it's newer than its own version, it downloads `publish/<platform>/SRKayAgent[.exe]`, verifies it against
the publisher's signing key (`publish/<platform>/SRKayAgent[.exe].sig`), and only then replaces itself - silently,
no questions. A tampered or substituted file here is rejected by that signature check, so this repo itself never
needs to be trusted or kept secret.

## Releasing a new version
Build + sign with the scripts in `../preoff_agent/build/` (they write straight into `publish/<platform>/` here and never
commit or push), then review the three changed files per platform in VS Code and push - that's the whole release.
The employee is asked for their work e-mail only once, on first run; updates reuse the stored identity silently.
