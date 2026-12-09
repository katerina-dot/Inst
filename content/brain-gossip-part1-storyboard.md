# Brain Gossip, Part 1: "Nobody's watching as much as you think" — storyboard v4 (approved shots)

Voiceover: `brain_gossip_part1_voice_v2.mp3` (45.2 s, Katrine clone, v3 + voice changer, last question cut, +10%).

| # | Time (s) | Voiceover | Clip | Why this shot | On-screen text |
|---|---|---|---|---|---|
| 1 | 0.0–3.0 | You think everyone noticed that embarrassing thing you did? | IMG_6375 | hand over face, cringe | hook card |
| 2 | 3.0–4.2 | Most of them didn't. | IMG_9663 | promenade, people walk past, nobody looks | |
| 3 | 4.2–7.3 | There's an experiment from Cornell I think about all the time. | IMG_0446 | at the table in glasses, thinking | |
| 4 | 7.3–11.1 | Students had to walk into a room wearing a really embarrassing T-shirt. | IMG_6678 | walking in a striped T-shirt, looks back | |
| 5 | 11.1–14.1 | Afterwards, they guessed about half the room had noticed. | IMG_6548 | sitting on a stone wall reading, in her own world | 50% |
| 6 | 14.1–16.8 | In reality, it was less than a quarter. | IMG_9625 | calm sea, sailboats: tiny, far | < 25% |
| 7 | 16.8–19.7 | So why are we so sure everyone's looking? | IMG_9623 | pensive in the car | |
| 8 | 19.7–21.9 | Okay, brain gossip time. | IMG_9967 | playful turn to camera | BRAIN GOSSIP |
| 9 | 21.9–25.4 | You're the only person who sees your day from the inside, | IMG_5063 | mirror: watching yourself | |
| 10 | 25.4–27.6 | every awkward second of it. | IMG_4498 | close-up pout, flower in hair | |
| 11a | 27.6–29.9 | Your brain uses that as the measuring stick | IMG_0425 | pouring coffee = measuring | |
| 11b | 29.9–32.2 | and assumes everyone else saw it too. | IMG_9717 | terrace by the sea, absorbed in her tablet | |
| 12 | 32.2–34.7 | Psychologists call it the spotlight effect. | IMG_5798 | backlit by the sun = spotlight | the spotlight effect |
| 13 | 34.7–36.0 | And here's the good part. | IMG_6250 | with the cat, soft turn | |
| 14 | 36.0–39.2 | Everyone else is walking around under their own spotlight, | IMG_9582 | strangers in the sun | |
| 15 | 39.2–41.5 | busy worrying about their own T-shirt, | IMG_7975 | by the lighthouse in the sun | |
| 16 | 41.5–45.2 | which means you have a lot more freedom than you think. | IMG_1988 | balcony, sea, white dress | |

Rejected by Katrine in v1: IMG_7775, IMG_0325, IMG_5219, IMG_0070, IMG_6093, IMG_9581.
Rejected in v2: IMG_6324 (slot 5), IMG_9696 (slot 11).

## Edit v3: style and animation (draft for Katrine's approval)

Style chosen by Katrine:
- Instrument Serif in white with a soft shadow, accent words in italic.
- A static frame of her white lace, on the sides only and thinner (no top or bottom).
- Full subtitles for the whole voiceover, not just key phrases.

| # | Animation | Where | Source (HyperFrames registry) |
|---|---|---|---|
| A | Subtitles word by word: each word fades in from a soft blur with a slight rise; accent words are italic and 1.3x larger; each phrase blurs out | the whole video, position switching top / bottom with the shot | `soft-blur-in` + `caption-editorial-emphasis` |
| B | Slow camera move: zoom in on odd shots, zoom out on even ones (7%) | every shot | `yt-camera-move` |
| C | Blur transition between shots (0.3 s) | only at the 3 section breaks: 19.7 (brain gossip), 32.2 (spotlight), 41.5 (finale) | `transitions-blur` (xfade hblur) |
| D | Spotlight infographic, drawn after Katrine's reference: "in our minds", one person in the light | 33.3–34.7 | own drawing (SVG) |
| E | Same infographic, "in reality": the light switches on over each person in turn | 36.9–39.2 | own drawing (SVG) |
| F | Warm light leak | 19.6 (brain gossip) and 43.5 (freedom) | `organic-light-leak-overlay` |

## Edit v4 (current)
- Voice: take 2, recorded with eleven_v3 at stability 0.0 ("Creative") with audio tags [laughs softly], [chuckles], [excited] and [sighs happily]. It was then converted to Katrine's voice with speech-to-speech at stability 0.3. Pauses longer than 0.35 s are shortened to 0.28 s, and the track is sped up by 5%. Length is 47.2 s.
- Shot 1 is now IMG_7289: only the face with the "oh", 0–1.6 s of the source, slowed down to fill 4.7 s.
- Animations removed (A, B, C and F). Kept: the spotlight pictures D and E, plus full subtitles that appear one phrase at a time.
- Static lace frame on the sides only, thinner (115 px).
