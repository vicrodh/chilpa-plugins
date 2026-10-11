---
name: create-chilpa-plugin
description: Create or update a Chilpa plugin with a valid manifest, the matching WASM or process contract, permission boundaries, and host integration checks. Use for plugin authoring, not for unrelated Chilpa app changes.
---

# Create a Chilpa plugin

Build the requested plugin in its own `chilpa-pg-<name>` repository or the
location the user chose. Ask what the plugin should do only when the
available code and request do not answer it. Follow that repository's agent
instructions. Keep public code and documentation in English and avoid
provider names in shared host code when the project rules require it.

## Choose the interface

- Read [references/wasm.md](references/wasm.md) for a plugin that can use
  host-mediated HTTP, storage, clock, and logging. Start from the SDK's
  `examples/hello-source` for a catalog-only source or `fixture` for
  search, browsing, and resolution.
- Read [references/process.md](references/process.md) when native code,
  a separate process, or self-managed account credentials are necessary.
  The host currently starts process plugins only on Linux.

If a `chilpa-plugins` checkout is available, also read its current
`wiki/` page for the selected runtime and its `docs/` contract for any
optional process feature. Check the target Chilpa host code or pinned
version before claiming a feature works. Do not turn a design document
into an advertised capability without host evidence.

## Guardrails

1. Pin the plugin to a reviewed immutable SDK commit or tag and check the
   target host's pin. Keep manifest `api_version`, process `protocol`,
   and Git tag names distinct.
2. Request only manifest permissions the implementation uses. Check
   network hosts, storage, account ownership, selected folders, and
   cross-plugin access against the target host's manifest validator.
   Do not add wildcard network access for an ordinary plugin.
3. Preserve stable opaque IDs from discovery through later operations.
   Mark audio unavailable when a stream cannot actually be resolved
   through the supported delivery path.
4. Keep credentials, stream URLs, resolution tickets, and private data out
   of logs and test output. A process plugin with `own_account` must
   explain where it keeps credentials; Chilpa cannot enforce that claim.
5. Test the implemented behavior with malformed and empty replies,
   permission denial, timeouts, and restart or replacement where relevant.
   Compile the target artifact and load that exact package in an isolated
   Chilpa profile. Report any integration check that could not run.

Produce the plugin, its manifest, meaningful tests, and build or package
instructions. Report the selected runtime, requested permissions, SDK and
host pins, test results, and remaining limitations. Publishing, installing
into a real user profile, or changing live accounts requires authorization
from the task or session; this skill grants none.
