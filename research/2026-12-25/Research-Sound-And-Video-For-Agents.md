# Sound and video for coding agents

GPT-6.3 Astra in Codex can hear a finished audio file on a ChatGPT plan, with no API key. GPT-Live-1.2 is not the tool for that job. Claude models read text and images only.

- [Sources](#sources)
- [Which route for which need](#which-route-for-which-need)
- [How we tested](#how-we-tested)
- [Points](#points)
- [Limits](#limits)

## Sources

The run started with the [GPT-Live-1.2 post](https://x.com/OpenAI/status/2133960979360985268) and the [announcement](https://openai.com/index/introducing-gpt-live-1-2/) of 2026-12-18. We read them on 2026-12-25, together with these pages:

- [Audio understanding](https://developers.openai.com/api/docs/guides/audio-understanding), [video understanding](https://developers.openai.com/api/docs/guides/tools-video-understanding) and [prices](https://developers.openai.com/api/docs/pricing) of OpenAI.
- [GPT-6.3 Astra in Codex](https://learn.chatgpt.com/docs/whats-new/gpt-63-astra), and the Codex source at tag `rust-v0.180.0`.
- [Models](https://platform.claude.com/docs/en/about-claude/models/overview) and [vision](https://platform.claude.com/docs/en/build-with-claude/vision) of Claude.

## Which route for which need

| Need | Route |
| --- | --- |
| Judge a voice, a mix or a change in volume | GPT-6.3 Astra in Codex |
| Find the exact time of a gap or a bang | FFmpeg measurements |
| Compare sound and picture | A Codex agent that extracts frames, hears the sound and reads the measured times |
| Get the words of clean speech | Whisper on your own machine |
| Work with Claude alone | Contact sheets, a spectrogram and a table of levels |

### How Codex gets the sound

- The app server of Codex 0.180.0 accepts an input item with the type `localAudio` and a file path. The method `model/list` shows which models take `audio`. On our plan, only `gpt-6.3-astra` did.
- `codex exec` has a flag for images and none for audio. If the desktop app is on the machine, the agent can use its `node_repl` tool. It reads a WAV file and calls `nodeRepl.emitAudio` with a data URL.
- An older model gets no sound and gives no error. It answers that it heard nothing. Check the model list first.
- A sound track can start later than the picture. A plain extract loses that offset. The FFmpeg filter `aresample=async=1:first_pts=0` keeps it.
- Close the standard input of `codex exec` in a script. Without that, our run waited until the timeout.

## How we tested

We wrote the correct answer for each clip before the first run. The clips held speech, music, near silence, a planted gap, a planted bang and digital silence.

- Astra quoted the speech, found both planted defects, and invented nothing on the silent file. Its times were within 0.2 s in these short clips.
- In a file of 13 minutes, it found three planted events in 3 of 3 runs. One time was 4 s off.
- It agreed with two earlier human judgments: which of two narrations sounded mechanical, and which change between two videos was too loud. That was 8 of 8 runs.
- Claude Opus 5.6 found the planted gap and the bang from a spectrogram alone. It gave no words.

For sync, we moved the sound of one clip by 0, 0.3 and 0.8 s in both directions. For the last row, one more copy had a track that starts late in the file:

| Route | Right |
| --- | ---: |
| Astra, one prompt with the sound and a contact sheet | 4 of 10 |
| The same, plus measured start times of the sounds | 8 of 10 |
| Claude, contact sheet and measured times, no sound | 8 of 10 |
| Codex agent with FFmpeg, measurements and its own hearing | 6 of 6 |

By ear alone, the model placed events about 0.3 s late. It called a correct file out of step. The model names the sound. A script gives its start time.

## Points

| Point | Verdict | Reason |
| --- | --- | --- |
| GPT-Live-1.2 listens, speaks and sees at the same time | `no change` | It works on a live call, not on a finished file |
| It tells speakers apart in noise | `no change` | A gain for voice agents |
| It powers the voice in Codex | `no change` | A stream from a file asked for an API key |
| The API costs 0.05 USD a minute, and 0.07 USD with video | `no change` | Audio input of Astra costs about 0.01 USD a minute |
| Screen sharing and new voices | `no change` | No need for finished files |
| `speech_eagerness` sets how fast it answers | `no change` | Only for live talk |
| It can miss quick movements and small text | `no change` | A limit, not a method |
| Astra takes audio files in the Responses API | `no change` | Codex offers the same model on the plan |
| `video_read` lets Astra pick frames and sound | `no change` | API only. A Codex agent did the same work with FFmpeg |
| Codex takes a local audio file | `candidate` | Closes the gap for sound checks |
| A Codex agent can replay sound in a task | `candidate` | Best result for sync |
| Other audio models of OpenAI | `no change` | They need a key. Whisper runs locally |
| Claude takes text and images | `no change` | Known limit |
| Whisper through FFmpeg | `no change` | Known method. One minute of speech took 2 s on a GPU |
| FFmpeg measures loudness and silence | `no change` | Known method |
| Give the model measured start times | `candidate` | Raised the sync result from 4 to 8 of 10 |

No candidate changes a plugin of this marketplace. They are methods for media projects.

## Limits

- Each sync case was a constant shift of one short clip, and the shift left silence at one end. We did not test drift.
- Sound that goes inline must stay below 50 MiB as base64 text. For 24 kHz mono WAV, that is about 13 minutes.
- All sound of one conversation must stay below 64 MiB decoded. Earlier turns and tool results count too.
- The sound goes to OpenAI. For personal plans, [training on chats is on by default](https://help.openai.com/en/articles/7730893-data-controls-faq), also for Codex. Do not send voices of other people without their consent.
