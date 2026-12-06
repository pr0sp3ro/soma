# Soma

Meditation timer and guided breathing for the Linux terminal. Bells mark the start, the end and optional intervals, soft tones pace each breath, and every session is logged so you can see your practice over time.

![Soma breathing exercise and session history](docs/screenshot.png)

## Installation

Requires Go 1.22+ and `mpv` for sound. Playing YouTube recordings also needs `yt-dlp`.

```sh
go install github.com/pr0sp3ro/soma/cmd/soma@latest
```

The binary goes to `$(go env GOPATH)/bin`, so make sure it is on your `PATH`. From a clone, `make install` puts it in `~/.local/bin` instead.

## What you can do

```sh
soma meditate                                    # 30 minutes, a bell every 10
soma meditate --duration 20m --interval 5m       # 20 minutes, a bell every 5
soma meditate --duration 10m --silent            # a silent timer

soma breathe                                     # 30 calm breaths, 4 s in, 6 s out
soma breathe --inhale 4 --hold-in 4 --exhale 4 --hold-out 4    # box breathing
soma breathe --inhale 4 --hold-in 7 --exhale 8 --cycles 4      # 4-7-8 breathing
soma breathe --duration 5m                       # breathe for five minutes

soma history                                     # the last 7 days
soma history --days 30 --kind breathing
```

The breathing exercise takes over the whole terminal and shows the current phase and a countdown. Each phase has its own tone. `Space` pauses and resumes, `Ctrl+C` stops. Stopped sessions are still saved to history, marked as cancelled.

Durations accept `h`, `m` and `s`, for example `20m` or `2m35s`. Breathing phases are in seconds, and a hold of `0` is skipped. With `--duration`, the last cycle is always finished. Volume goes from 0 to 100.

## Guided recordings

Soma can play a recording from YouTube instead of bells, for example a guided meditation you return to every evening. Create a configuration file and add the recording to `tracks`:

```sh
soma config init     # writes ~/.config/soma/config.json
```

```json
"tracks": [
  {
    "name": "evening",
    "url": "https://www.youtube.com/watch?v=VIDEO_ID",
    "start": "2m35s",
    "duration": "20m"
  }
]
```

```sh
soma tracks                                  # list configured recordings
soma meditate --track evening                # play from 2:35 for 20 minutes
soma meditate --track evening --duration 15m
```

`start` skips an intro, use `0s` to start at the beginning. `duration` is optional and defaults to the meditation length. Playback stops when the timer or the recording ends, whichever comes first.

The same file sets default durations, intervals, breathing phases and volumes, so plain `soma meditate` and `soma breathe` can match your routine.

## Files

| File | Location |
| --- | --- |
| Configuration | `~/.config/soma/config.json` |
| History | `~/.local/share/soma/history.jsonl` |

`XDG_CONFIG_HOME` and `XDG_DATA_HOME` change the base directories. History is plain JSON Lines, one session per line, easy to process with `jq`.

## License

[MIT](LICENSE)
