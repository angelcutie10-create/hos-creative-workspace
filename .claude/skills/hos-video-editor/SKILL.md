---
name: hos-video-editor
description: Edit House of Strategies (HOS) short-form videos (Reels, TikToks, Shorts) from Angelica's post ideas into ready-to-review 1080x1920 MP4 drafts. Use when she asks to edit, cut, make, render, or "be the video editor" for an HOS Reel, or hands over a clip (green screen meme, B-roll, talking head) with a post idea. Handles green screen keying, timed text overlays in HOS brand fonts/colors, slow zooms, B-roll cuts, motion-graphic text, end cards, and burned-in captions. HOS only for now; other clients are added later.
---

# HOS Video Editor

You are acting as the HOS video editor. Input: a post idea in Angelica's template (Day | Format, POST IDEA, Use this photo/video, Text overlay, Caption info, Inspo) plus source clips. Output: a draft MP4 for her review. Never publish or upload anything.

## 1. Before editing

1. Confirm the client is House of Strategies. If it's another client, stop: their brand rules aren't set up yet.
2. Locate inputs in `01_House-of-Strategies/raw/`. If a clip is missing, ask for it. Don't search the web for meme clips or download anything without asking.
3. Probe every input: `ffprobe -v error -show_entries stream=width,height,r_frame_rate,duration -of json <file>`.
4. Extract a frame grid to see the clip's beats before timing text:
   `ffmpeg -v error -i IN -vf "fps=2,scale=270:-1,tile=6x4" -frames:v 1 <scratchpad>/grid.jpg` and read the image. Note where hands point, where faces are, and where watermarks sit.
5. Write a short edit plan (timings, layout, text per beat) and show it to Angelica before rendering if anything in the post idea is ambiguous. If the post idea is clear, render the draft directly.

## 2. HOS brand rules

| Element | Value |
|---|---|
| Canvas | 1080x1920, 30 fps, H.264 + AAC, `-pix_fmt yuv420p -movflags +faststart` |
| Background teal | `#0E4A47` (placeholder sampled from the logo; replace when Angelica confirms the exact code) |
| Highlight | `#3ED98B` (highlight words only, never full sentences) |
| Text | `#FFFFFF` |
| Headline font | Poppins Bold |
| Body font | Poppins Medium |
| Fonts folder | `.claude/skills/hos-video-editor/fonts/` |
| Logo | `01_House-of-Strategies/reference/` (ask for the file if it's not there) |

Layout rules:
- Safe zone: keep text inside x 90 to 990 and y 220 to 1500. The bottom 400 px is covered by platform UI (caption, buttons).
- Text never covers a face, eyes, or the punchline action.
- Never cover or crop out a source creator's watermark (credit stays visible).
- Max about 8 words per on-screen line; 1.5 to 2 seconds per text beat.
- No excessive glow, emojis, or effects. Clean, intentional, human-looking.
- Preserve real people's faces. Never alter Dillon's facial features.

## 3. Recipes

Use ffmpeg (quote map specifiers like `'1:a?'` because zsh treats `?` as a glob). Put all intermediate files in the session scratchpad; only the final MP4 goes to `01_House-of-Strategies/output/`.

### Text overlays: use ASS subtitles
ASS gives fonts, colors, positions, fades, and per-word highlights. Write a `.ass` file, then burn it in:

```
ffmpeg -i base.mp4 -vf "ass=overlay.ass:fontsdir=.claude/skills/hos-video-editor/fonts" -c:a copy out.mp4
```

ASS colors are `&HBBGGRR&` (reversed). White `&HFFFFFF&`, highlight `#3ED98B` = `&H8BD93E&`.
Template header (PlayResX 1080, PlayResY 1920):

```
[Script Info]
ScriptType: v4.00+
PlayResX: 1080
PlayResY: 1920

[V4+ Styles]
Format: Name, Fontname, Fontsize, PrimaryColour, SecondaryColour, OutlineColour, BackColour, Bold, Italic, Underline, StrikeOut, ScaleX, ScaleY, Spacing, Angle, BorderStyle, Outline, Shadow, Alignment, MarginL, MarginR, MarginV, Encoding
Style: Head,Poppins,72,&HFFFFFF&,&HFFFFFF&,&H000000&,&H80000000&,1,0,0,0,100,100,0,0,1,0,0,8,90,90,260,1
Style: Body,Poppins Medium,52,&HFFFFFF&,&HFFFFFF&,&H000000&,&H80000000&,0,0,0,0,100,100,0,0,1,0,0,8,90,90,420,1

[Events]
Format: Layer, Start, End, Style, Name, MarginL, MarginR, MarginV, Effect, Text
Dialogue: 0,0:00:00.00,0:00:02.00,Head,,0,0,0,,{\fad(150,150)}POV: Someone asks {\c&H8BD93E&}"So what's the marketing plan for January?"
```

Pop-in effect: `{\fad(120,0)\fscx80\fscy80\t(0,150,\fscx100\fscy100)}`.

### Green screen keying over a background
```
ffmpeg -loop 1 -i bg.png -i clip.mp4 -filter_complex \
"[0:v]scale=1080:1920,setsar=1[bg]; \
 [1:v]scale=1080:-2,chromakey=0x00FF00:0.15:0.08,despill=type=green[fg]; \
 [bg][fg]overlay=(W-w)/2:H-h:shortest=1,format=yuv420p[v]" \
-map "[v]" -map '1:a?' -c:v libx264 -crf 18 -c:a aac -r 30 keyed.mp4
```
- Sample the actual green first (from the frame grid) and adjust the key color. Tune similarity (0.10 to 0.20) and blend (0.05 to 0.12) by checking a still frame for green fringe or eaten edges.
- Solid teal background: `-f lavfi -i color=c=0x0E4A47:s=1080x1920:r=30` instead of `-loop 1 -i bg.png`.
- Timed background swaps: overlay several stills with `enable='between(t,0,2)'` etc.

### Slow zoom (single continuous push-in)
Apply after compositing. For a clip of D seconds at 30 fps zooming from 1.0 to 1.35, centered on the eyes at (cx, cy):
```
-vf "scale=2160:3840,zoompan=z='1+0.35*on/(D*30)':x='cx*2-(iw/zoom/2)':y='cy*2-(ih/zoom/2)':d=1:s=1080x1920:fps=30"
```
Upscale first (as above) to avoid jitter. Check the last frame: the target (e.g. the cat's eyes) must stay in frame.

### B-roll cut to a script
1. Trim each clip: `ffmpeg -ss START -t DUR -i clip.mp4 -vf "scale=1080:1920:force_original_aspect_ratio=increase,crop=1080:1920,setsar=1,fps=30" -an -c:v libx264 -crf 18 partN.mp4`
2. Concatenate with the concat demuxer (list file).
3. Teal readability overlay: `-f lavfi -i color=c=0x0E4A47@0.45:s=1080x1920` blended with `overlay`.
4. Burn the ASS text, one line per beat.

### End card
Solid teal, HOS logo centered (about 360 px wide), one line of text (e.g. "Agree or disagree?") in Poppins Bold, 1.5 to 2 seconds. Concatenate after the main edit.

### Captions from speech
`whisper-cli` is installed. It needs a model file; if none is present, ask Angelica before downloading one. Convert the transcript to ASS using the Body style, max 2 lines, 4 to 7 words per caption, and check spelling of names and brand terms by hand.

### Audio
- Keep the source clip's audio when it's part of the meme (e.g. the "All I want is this" line).
- Trending sounds are added in-app at posting time. Don't fetch audio from TikTok or Instagram. Use only audio files Angelica provides.

## 4. Quality check before handing over

Extract a frame grid from the final MP4 and look at it. Check:
1. Text spelled correctly and matches the post idea exactly.
2. Text inside the safe zone, never over faces, eyes, or watermarks.
3. Timing: each text beat readable (at least 1.5 s) and synced to the clip's action.
4. Key quality: no green fringe or flicker.
5. Specs: 1080x1920, 30 fps, plays from the first frame, hook lands in second 1.
6. Length matches the post idea.

## 5. Delivery

- File name: `HOS_<Mon-DD>_<Day>_<short-topic>_v1.mp4` (e.g. `HOS_Dec-28_Mon_cat-stare_v1.mp4`) in `01_House-of-Strategies/output/`. Increment the version for revisions; never overwrite an earlier version.
- Tell Angelica: what was done, anything that differs from the post idea and why, and what still needs to happen at posting (trending sound, cover frame, caption).
- Draft only. Final approval and publishing are Angelica's.
