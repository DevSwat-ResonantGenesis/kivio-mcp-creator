# Security policy

## Reporting a vulnerability

Please report security problems privately, not in a public issue:

- GitHub: use **Report a vulnerability** on the Security tab of
  <https://github.com/louienemesh/kivio-mcp-creator> (private advisory), or
- KiVio Studio: open a support ticket from your creator dashboard at
  <https://studio.kivioworld.app/creator/dashboard> with "Security" in the subject.

Include the package version (`npm ls -g @kiviocreatorsmcp/mcp-creator`),
what you found, and how to reproduce it. We answer within 3 working days
and tell you when a fix is published.

## Supported versions

Only the latest published version of `@kiviocreatorsmcp/mcp-creator`
receives fixes.

## Scope

This package is a thin client for the KiVio Studio creator API. It stores
one creator token in `~/.kivio/token.json` (file mode 0600) and sends it
only to the KiVio API (`https://api.kivioworld.app`, or `KIVIO_API_BASE`
if you set it). Problems in the KiVio Studio service itself are also in
scope; please do not test against other creators' accounts.
