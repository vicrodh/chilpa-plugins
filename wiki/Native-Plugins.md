# Native process plugins

Use a process plugin when the WASM host calls are insufficient, for
example when an existing native library needs its own runtime. Chilpa
currently starts these plugins only in its Linux sandbox. A package has
`manifest.json` with `"runtime": "process"` and an executable named
`plugin`. The package is inspected and approved before the process starts.

## Wire protocol

Read one JSON-RPC 2.0 object per line from standard input and write one
object per line to standard output. Reserve standard output for protocol
messages and send diagnostics to standard error. Echo each request's
`id` in its result or error. Keep reading input while another request
waits on a service or on a `host.reply`; the host can make concurrent
calls.

The first request is `initialize`. The host sends `protocol: 1`,
`playback_events: 1`, a host name and version, `/data`, `/cache`, and a
locale. Answer with `protocol: 1` and the implemented capabilities:

```json
{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocol":1,"playback_events":1,"host":{"name":"chilpa","version":"0.1"},"data_dir":"/data","cache_dir":"/cache","locale":"en"}}
{"jsonrpc":"2.0","id":1,"result":{"protocol":1,"capabilities":{"search":true}}}
```

The host rejects another protocol number. The manifest's `api_version: 1`
is a separate package check. Advertise `search`, `pages`,
`track_quality`, `track_lyrics`, `playback_events`, `playlist_edit`, `folder_edit`,
`playlist_import`, `downloads`, or other capability fields only after
implementing their methods and testing them against the current host.
The capability map is a negotiation result, not a manifest permission.

## Source methods and extensions

A source generally starts with `search` and `track.resolve`. Catalog
pages use `page.get` and `page.action`; the detailed document shape is in
`docs/native-pages.md` in this repository. Retain opaque references
unchanged until the plugin interprets them. Add optional contracts only
when needed:

For opted-in artist scenes, return artist cards with working references
from `search` and resolve them through `page.get`. Set
`scene_search_limit` in the `initialize` capabilities to cap the plugin's candidate
searches across the scene (`0..1000`; default five, at most 100 per page). Choose the limit from the
provider's quota and verify it in a packaged host smoke. The detailed match
rules are in `docs/native-pages.md`.

| Contract file | Use |
| --- | --- |
| `docs/native-pages.md` | Pages, library cards, quality, and playlist actions |
| `docs/playback-events.md` | Resolution tickets and measured playback reports |
| `docs/resolve-purpose.md` | Telling a resolve for the listener from a read-ahead |
| `docs/plugin-cooperation.md` | Host broker for reading catalogs and selected playlist writes |
| `docs/track-lyrics.md` | Lyrics for this source's own tracks |
| `docs/native-analysis.md` | The current Mood analyzer contract and model ownership |

For broker work, send a `host.request` notification and correlate its
`id` with a later `host.reply`. Do not call another plugin directly or
read its data. A timed-out write can already have succeeded, so do not
blindly retry it. The manifest separately declares `plugins_read`,
`library_read`, or `playlists_write` when those operations are used.

## Account and file boundaries

Declare `own_account` only when the plugin really authenticates and
stores its own credential. Chilpa cannot verify that declaration or erase
that credential. If Chilpa owns the auth flow, use the manifest's `auth`
field instead. Never put tokens, stream URLs, or resolution tickets in
logs. Use the `data_dir` and `cache_dir` paths in `initialize`. On Linux
they are `/data` and `/cache`; other hosts can supply different paths. A
process that needs storage before `initialize` reads
`CHILPA_PLUGIN_DATA_DIR` and `CHILPA_PLUGIN_CACHE_DIR` when set, with the
Linux paths as fallbacks. Selected export folders require
`folder_write`; a plugin cannot infer access from a path in a request.

Test a process plugin with concurrent requests, a closed pipe, timeouts,
malformed input, failed login, and a package installed in a clean Chilpa
profile. Check the current host implementation before relying on a
particular optional method.
