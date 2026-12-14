# <채널 또는 프로젝트 이름>

<!--
Content production project: writing, images, diagrams, voice and video.
General coding principles come from ~/.claude/CLAUDE.md; this file adds the content workflow.
Voice, audience and visual identity live in BRAND.md.
-->

## About

- What we make: <e.g. "YouTube Shorts and blog posts about home coffee brewing">
- Channels: <YouTube / blog / Instagram / newsletter ...>
- Brand voice, audience and look: see `BRAND.md`. Read it before writing or designing anything.

## Folder layout

- `briefs/<slug>.md`: one brief per piece, copied from `briefs/_template.md`
- `writing/<slug>/`: scripts, posts, captions, titles
- `assets/`: images, audio, footage. Every external or generated file is logged in `assets/SOURCES.md`
- `assets/audio/<slug>/`: narration generated with VoiceStudio
- `videos/<slug>/`: one HyperFrames project per video
- `out/`: rendered files (not committed)

Use the same `<slug>` (lowercase, hyphens) for a piece across all folders.

## Workflow

1. **Brief first.** Do not start production without a brief in `briefs/`. If there is none, draft one from the request and ask the user to confirm it.
2. **Writing.** Follow `BRAND.md`. For any text that will be published (script, post, caption), run `/humanizer` on the draft before showing the final version.
3. **Assets.** Prefer the user's own footage and photos in `assets/`. Log every new asset in `assets/SOURCES.md` the moment you add it.
4. **Voice.** Use the `voicestudio` MCP tools (local, no cost):
   - Narration: `generate_speech` with the voice named in `BRAND.md`. Generate one file per scene or paragraph so a single line can be redone without re-rendering the rest. Move each file from the returned `output_path` into `assets/audio/<slug>/` with a numbered name (`01-intro.wav`) and log it in `assets/SOURCES.md` (tool, voice, text).
   - Subtitles: run `transcribe` on the final narration and use its text and timing, so captions match what is actually said.
   - If a result comes back as inline base64 instead of a file path, stop and tell the user: the output mode is not set to `files` (see INIT.md 1-2).
5. **Video.** Use the `/hyperframes` skill. Create the project in `videos/<slug>/`, show a preview (`npx hyperframes preview`) and get the user's approval before the final render. Render into `out/`.
6. **Diagrams.** Use the `diagram-design` skill and match `BRAND.md` colors and fonts.

## Facts and rights

- Do not invent facts, numbers, quotes or sources. Mark anything unverified with `[확인 필요]` and list those items at the end of the reply.
- Use only assets the user has rights to: their own, licensed, or clearly free to use. Record source, license and author in `assets/SOURCES.md`. For generated assets, record the tool and the prompt.
- Clone or imitate a voice or face only if it is the user's own or the person has consented. Never imitate a real person, brand or channel.
- Music: royalty-free or licensed only, logged like any other asset.

## Cost

- Before any step that calls a paid service (image, video or voice generation APIs, cloud rendering), say what it will call, roughly how many times, and the estimated cost, then wait for approval.
- Local tools (HyperFrames local render, FFmpeg, VoiceStudio, local image engines) need no approval.

## Checks before claiming done

- Text: the `/humanizer` pass is done, and every `[확인 필요]` item is either resolved or listed for the user.
- Video: the render finished without errors. Check the output and quote the result:

  ```bash
  ffprobe -v error -show_entries format=duration:stream=width,height -of default=nw=1 out/<file>.mp4
  ```

  Duration and resolution must match the brief.
- Narration: every audio file used is in `assets/audio/<slug>/` and logged; captions come from `transcribe`, not from the script text.
- Every asset used in the piece is in `assets/SOURCES.md`.
