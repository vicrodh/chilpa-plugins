# Native analysis contract

I use `"kind": "analyzer"` and `"runtime": "process"` for an audio
analyzer. The current host implementation selects `app.chilpa.mood` by ID
and understands six mood scores plus a 1,280-value similarity vector. The
kind alone does not make an arbitrary analyzer run during Analyze. I check
the target host before building another analyzer.

The plugin responds to `initialize` with `protocol: 1` and
`capabilities.analyzer: 1`. It also serves `settings.open` and
`settings.submit` if it advertises `capabilities.settings: true`. The host
calls `analysis.status` after its own tempo, key, and loudness pass. Mood
can be off by default; in that state the host skips plugin analysis. When
enabled, the plugin downloads its own pinned models into its cache. The
model server never receives the user's audio.

| Method | Request | Result |
| --- | --- | --- |
| `analysis.status` | `{}` | `{"enabled":true,"ready":true,"version":1}` |
| `analysis.ensure` | `{}` | `{"ready":true,"version":1}` after missing models are downloaded and checked |
| `analysis.begin` | `{"sample_rate_hz":44100}` | `{"stream":"opaque-token"}` |
| `analysis.append` | `{"stream":"opaque-token","pcm_i16_le":"..."}` | `{"received":1234}` |
| `analysis.finish` | `{"stream":"opaque-token"}` | Six scores, vector, and version |
| `analysis.abort` | `{"stream":"opaque-token"}` | `{"aborted":true}` |

`pcm_i16_le` is base64 encoded, little-endian, signed 16-bit mono PCM.
Chilpa decodes the local file and sends a centered excerpt of at most 60
seconds. Each request stays below the process line limit. A plugin accepts
only one active stream, caps its bytes by sample rate and duration, and
discards an aborted stream. Chilpa does not grant it access to the music
folder. A score must be finite and between zero and one; the vector must
contain 1,280 finite numbers. The host rejects malformed results.

The `scores` object has `mood_happy`, `mood_sad`, `mood_relaxed`,
`mood_aggressive`, `mood_party`, and `danceability`. The host stores these
with the analyzer ID and model version, then updates its generated Mood
playlists after Analyze. Disabling the plugin leaves existing playlist
contents in place until the next enabled analysis.

I use the Mood plugin's local source and test package as the implementation
example until its repository is published.
