# Process contract

Set `"runtime": "process"` in `manifest.json` and package an executable
named `plugin`. The target host currently launches it only inside the
Linux sandbox. It speaks JSON-RPC 2.0, one object per line on standard
input and output. Use standard error for diagnostics and return each
request's `id`. The host may make concurrent calls, so keep reading
input while another call waits.

The first host request is `initialize`; answer with `protocol: 1` and
only capabilities whose methods work. This is separate from manifest
`api_version: 1` and from manifest permission requests. The current host
passes `data_dir`, `cache_dir`, locale, host identity, and
`playback_events: 1` in its greeting. Linux supplies `/data` and `/cache`;
Do not hardcode those paths for other systems. For storage before
`initialize`, read `CHILPA_PLUGIN_DATA_DIR` and
`CHILPA_PLUGIN_CACHE_DIR` when present and fall back to the Linux paths.

For a source, verify `search` and `track.resolve` against the host
before adding optional contracts. In the `chilpa-plugins-sdk` checkout,
`docs/native-pages.md` covers `page.get`, `page.action`, library
cards, quality and playlist editing; `docs/playback-events.md` covers
measured playback; `docs/track-lyrics.md` covers this source's own
lyrics; and `docs/plugin-cooperation.md` covers `host.request` and
`host.reply`. Read the applicable contract and the target host code
before advertising its capability.

For artists to appear in an opted-in artist scene, implement
`search` artist cards with resolvable `artist:<id>` references and `page.get`
for those references. Read `docs/native-pages.md` and set
`scene_search_limit` to a measured total budget across scene pages; the host uses five when the field is
absent. Use zero when candidate lookups would exceed the account quota.

The broker grants only declared `plugins_read`, `library_read`, or
`playlists_write` operations. Do not read another plugin's files or
credentials or call it directly. A broker write that times out may have
committed; check its destination before retrying. Declare
`folder_write` for a selected export folder. Use `own_account` only
when the process owns its auth and disclose its credential storage honestly.
Never log credentials, stream URLs, or resolution tickets.

Test concurrent requests, malformed input, a closed pipe, timeout,
permission denial, startup, and restart. Run a host smoke against the
exact packaged executable in an isolated profile. A unit test of the
JSON-RPC handler alone does not prove the sandbox can launch it.
