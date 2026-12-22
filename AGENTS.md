# VivanceData community files

`./scripts/verify` is the gate, and CI runs it. Read [BRAND.md](BRAND.md) before
changing anything under `profile/`. The other root files are the defaults for
every repository in the organisation, so a change here changes them all.

## How we work

- **Corrections become checks:** a mistake corrected twice becomes a lint,
  type or test whose error names the fix; delete the prose once it lands.
  `scripts/agent_ratchet.py` fails any new suppression or uncited TODO.
- Simplest correct fix at the root cause, not the smallest diff. Later agents
  copy band-aids.
