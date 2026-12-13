# audio-file

Complete unpacked audio bundle (`2,296` audio files across 4 open-source / CC0 / CC-BY sound packs) plus `scripts/audio_kit.py` (`AudioTimeline` FFmpeg mixer with 43 curated presets and voice-over sidechain ducking).

## Included Packs (`assets/audio/`)

| Pack | Audio Files | Total Files | Size | Contents |
| :--- | ---: | ---: | ---: | :--- |
| `Meta-open-sound` | 1,583 | 1,656 | ~131.0 MB | Meta Piano, Nylon/Steel Guitar, Oculus Audio Pack 1 |
| `halloween-soundboard` | 275 | 304 | ~91.2 MB | Horror BGM loops, ambience, stingers, doors, weather, voices |
| `sfx-kit` | 320 | 327 | ~65.4 MB | Whooshes, risers, sub-drops, cinematic slams, pops, swipes |
| `SoundMonster` | 118 | 122 | ~23.7 MB | Dramatic/scary BGM loops & SFX |

## Quick Usage (`scripts/audio_kit.py`)

```python
from scripts.audio_kit import AudioTimeline, find_audio

ax = AudioTimeline(dur=30.0)
ax.add_bgm("bgm_horror", vol=0.22)
ax.add_sfx("door_creak", t=1.2, vol=0.75)
ax.add_sfx("jumpscare", t=8.0, vol=0.85)
ax.render("final_audio.m4a", voice_path="voiceover.mp3", duck_bgm=True)
```
