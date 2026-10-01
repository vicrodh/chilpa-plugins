# chilpa-plugins, the `sdk` branch

What a plugin needs to be built without Chilpa's own source: the types of the
protocol and the helpers that hide the ABI. The list of plugins is on `main`.

## Crates

- `chilpa-plugin-api`: the messages Chilpa and a plugin exchange. It depends
  on `serde` and nothing else. Chilpa itself builds against a pinned revision
  of this branch, so the host and a plugin share one definition.

The helpers that hide the ABI are not here yet.

## Using it

```toml
chilpa-plugin-api = { git = "<this repository>", rev = "<a commit of sdk>" }
```

Pin a revision, not the branch: a plugin and the Chilpa it runs in agree on
the protocol through the API version in the manifest, and a moving branch
breaks that quietly.
