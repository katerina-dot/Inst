# Voiceover settings (ElevenLabs)

- Voice: **Katrine** (`Q7qTUH7LuIdTqRWToOLp`), cloned from two recordings (Voice, V2).
- Model: `eleven_turbo_v2_5` (version "D", chosen by Katrine).
- Settings: stability 0.5, similarity 0.85, style 0.6, speaker boost on, speed 1.15.
- No automatic pause trimming: pauses are placed on purpose.

## Script markup
| In the script | Sent to the model | Effect |
|---|---|---|
| `*word*` | `WORD` (caps) | emphasis on the word (a hint, not guaranteed) |
| `/` | `<break time="0.3s" />` | short pause |
| `//` | `<break time="0.6s" />` | pause between thoughts |
| `!` `?` | kept | more emotion / rising tone |
| `.` | kept | natural small stop |
