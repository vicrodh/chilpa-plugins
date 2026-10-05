# chilpa-plugins, the `sdk` branch

What a plugin needs to be built without Chilpa's own source: the types of the
protocol and the helpers that hide the ABI. The list of plugins is on `main`.

## Crates

- `chilpa-plugin-api`: the messages Chilpa and a plugin exchange. It depends
  on `serde` and nothing else. Chilpa itself builds against a pinned revision
  of this branch, so the host and a plugin share one definition.
- `chilpa-plugin-sdk`: what a plugin written in Rust needs so it does not
  write the ABI by hand: the `plugin!` macro that declares the exports, the
  host calls (`http`, `store_get`, `store_set`, `now`, `log`), and a fake
  host for testing a plugin's logic natively.
- `fixture`: a plugin with fixed answers, used to test a host against a
  module built from Rust.

## Building a plugin

```
rustup target add wasm32-unknown-unknown      # once per machine
tools/build-plugin <crate dir> <out dir>      # leaves <out>/<id>/plugin.wasm and manifest.json
tools/install-dev <out>/<id> <XDG_DATA_HOME>  # copies it where a Chilpa run with that data home looks
```

The release profile matters: without `strip` a module of 170 KB weighs over
a megabyte.

## Using it

```toml
chilpa-plugin-sdk = { git = "<this repository>", rev = "<a commit of sdk>" }
```

Pin a revision, not the branch: a plugin and the Chilpa it runs in agree on
the protocol through the API version in the manifest, and a moving branch
breaks that quietly.

## Native playback lifecycle

I document the optional process-plugin extension in
[Playback events, version 1](docs/playback-events.md): resolution tickets,
audible start, measured progress and end, delivery and recovery semantics.
The host implements local output measurement and durable delivery; the
document covers compatibility, account cancellation and casting limits.

### Native library integration

I group native `search` results with local results by entity. A search reply
can contain `artists`, `albums`, `tracks` and `playlists` arrays. Each item
carries `kind`, a stable opaque `ref`, `title`, and optional `artist`, `album`,
`album_ref`, `image`, `year` and `quality`. The host retains the source identity
when opening an artist, release or playlist.

I list native playlists through `library.list` with `kind: "playlists"` and
mix them into the sidebar by default. In the plugin's Integration settings,
the listener can separate these into a source group or opt into showing
favorite albums in the global Albums view. These preferences survive package
replacement. Small source badges preserve the supplied icon's colors.

Library items can provide `added_at` and `updated_at` as Unix seconds,
`release_date` as an ISO date, `label`, `genre`, `duration_ms`, and `tracks`
as a track count. The host uses these fields for ordering; missing values
remain unknown. `default` preserves the source's returned order. Grouping and
sort direction are stored separately for each source route.

I show the manifest description and requested capabilities before enabling
an installed native package. Accepting them approves the displayed manifest
revision. Replacement packages need acceptance again. Uninstalling is
available from the plugin details, including when the plugin is disabled.
