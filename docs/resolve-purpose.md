# Resolve purpose, version 1

An optional extension for native process plugins on JSON-RPC protocol 1. It
tells a plugin whether a `track.resolve` is for a track the listener waits for
or for one the host reads ahead, so a source that can prepare only one track
at a time can serve the listener first. It adds no WASM export.

## Negotiation

A supporting host includes the feature in its `initialize` parameters:

```json
{"protocol":1,"features":{"resolve_purpose":1}}
```

A plugin that uses the purpose advertises it in its `initialize` result:

```json
{"protocol":1,"capabilities":{"resolve_purpose":1}}
```

Without the host feature, every request may say `"purpose":"play"`, the
host's read-ahead included, and the value carries no meaning. A plugin must
not act on it then.

## The request

```json
{"ref":"track:42","purpose":"play","output":{"max_rate":192000,"max_bits":24}}
```

- `play`: the first track the host opens after the listener asked for one: a
  new play, Next, Previous, a click, or the same track on another output.
- `preload`: any other open, such as the gapless read-ahead of the next track
  or a track opened after the one asked for could not be.

The purpose is a hint for scheduling. Both resolves return a playable
resource and a `resolution_id`; neither is a playback fact. Playback history
still comes only from [playback events](playback-events.md).

## A skip to a track read ahead

When the listener skips to the track the host is reading ahead and that
resolve has not answered yet, the host takes its answer and sends no new
resolve for it. To a plugin that advertises `resolve_purpose`, the host sends
the same `track.resolve` again with `"purpose":"play"`, and ignores its
answer. The plugin can treat it as the listener now waiting for that track.
