# child-rights-video-gen
Generative video workflow for child rights awareness, including prompts, scripts, and automation.

## WebM Export Note
- WebM (.webm) is a web-oriented container (typically VP9/AV1) suitable for lightweight HTML5 playback.
- Keep raw video exports (.webm, .mp4, .mov) out of Git via `.gitignore`; store prompts, scripts, and `.srt` captions in the repository.

## Repository Contents
- `online-safety-film.html` — Self-contained 2D animated educational short film (78 seconds, 16:9 `1920×1080`, `24fps`) with procedural Web Audio ambient sound design, Arabic/RTL caption toggle, 17% safe-zone guide, and built-in WebM export.
- `online-safety-captions.ar.srt` — Arabic/RTL subtitles ready for YouTube Studio.
- `online-safety-captions.ar.vtt` — Arabic/RTL subtitles in WebVTT format.
- `prompts/online-safety-short-prompt.md` — Creative brief, visual direction, and storyboard timeline.
- `.gitignore` — Excludes raw video exports (`.webm`, `.mp4`, `.mov`).

## Quick Start
1. Open `online-safety-film.html` in Google Chrome or Microsoft Edge.
2. Click Play to watch with ambient audio, or toggle **الترجمة العربية (RTL)** to preview captions in the reserved bottom safe zone.
3. Click **تصدير فيديو WebM** to export the `16:9 • 24fps` `.webm` file locally (ignored by Git).
4. Upload the exported video and `online-safety-captions.ar.srt` to YouTube Studio.
