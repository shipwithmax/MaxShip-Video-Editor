# MaxShip Video Editor

> **Open-source, agent-native video editing pipeline.** Plan, transcribe, cut, animate, render, and schedule — all from your terminal, all locally if you want.

This is the first ship in the [MaxShip](https://maxship.com) line. It's the tool I use every day to make my own videos. It's free, it'll always be free, and the public repo is the same code I run.

It's built for one person: the **subject-matter expert** who can talk for hours about what they know but gets stuck on the planning and editing. If that's you, this is for you.

```bash
git clone https://github.com/shipwithmax/MaxShip-Video-Editor.git MaxShip
cd MaxShip
npm install
./bin/vp init
```

That's it. 60 seconds to a working pipeline.

---

## Promise

Three things this project commits to and won't change:

1. **The license is MIT and stays MIT.** No relicensing, no rug-pulls, no "we changed our minds" later.
2. **Every feature in the public repo stays free, forever.** Paid stuff (custom brand kits, done-with-you services) is a *separate* offering — never a feature taken away from the free tier.
3. **The free version is the real version.** What you clone is what I use.

---

## What it does

```
PRE-PRODUCTION
  0. Plan       → talking points + on-screen prompter you record against

POST-PRODUCTION
  1. Log        → transcribe + extract director cues + flag fillers
  2. Assemble   → rough cut: fillers gone, "cut this" sections gone
  3. Enrich     → motion graphics, charts, lower-thirds (HyperFrames + GSAP)
  4. Polish     → fine cut: audio levels, transitions, color
  5. Render     → multi-format encodes (horizontal, vertical, square)
  6. Schedule   → Zernio drafts (you approve before publishing)
```

Each stage emits a real file you can watch or read. A client doesn't need to know what "rough cut" means — they watch `rough.mp4`, give notes, and see the result in `fine.mp4` later.

## Why this exists

Most video tools are built for editors. This one is built for the person *in* the video.

You speak naturally on camera. You say things like *"editor, keep this part"* or *"imagine a chart showing the numbers go from 2020 to 2024."* MaxShip listens for those phrases, extracts them as a **director's track**, and uses them to drive the rough cut and the motion graphics. You don't edit the video. You directed it while filming.

## Privacy & cost

- **Free forever** — the pipeline runs offline if you want. No API keys required to transcribe, cut, animate, or render.
- **Private by default** — local transcription via [NVIDIA Parakeet V2](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v2). Your footage never leaves your machine.
- **Optional cloud upgrades** — drop in a key for OpenAI, ElevenLabs, Deepgram, or Zernio if you want their features. Your call, never required.

## Project layout

After `vp init`, your projects live in `hangar/` with one folder per video:

```
hangar/Y26-04-25-my-first-video/
├── source.mp4
├── 0-plan/{brief.md, slides.html}
├── 1-log/{transcript.json, cues.json}
├── 2-assemble/rough.mp4
├── 3-enrich/{composition.html, enriched.mp4}
├── 4-polish/fine.mp4
├── 5-render/masters/{horizontal.mp4, vertical.mp4, square.mp4}
└── 6-schedule/zernio-drafts.json
```

You can re-run any stage independently. Don't like the rough cut? Re-run stage 2 with new notes. Want a different chart in the enrich? Edit `composition.html` and re-run stage 3. Polish stays untouched.

## Three starter layouts

Picked when you start a new project:

- **talking-head** — full-frame speaker, lower-thirds and overlays
- **split-screen** — speaker on one side, charts/slides on the other (great for B2B explainers)
- **vertical-short** — 9:16 for Shorts, Reels, TikTok with auto-captions

## Ship status

This is a **working draft**. Phase 1 (scaffold) is shipped. Phase 2 (real-world test drive) is happening now. Phase 3 (public launch) lands by end of week.

See [Linear GU-414](https://linear.app/goingup/issue/GU-414) for the roadmap.

## Get the playbook

Sign up for **The Subject-Matter Expert's Video Playbook** — a step-by-step guide with troubleshooting, common pitfalls, and the prompts I feed my AI editor to supercharge each stage. *(Coming with the public launch.)*

## License

[MIT](./LICENSE) — use it, fork it, ship with it. Credit appreciated, never required.

## Built on

- [HyperFrames](https://github.com/heygen-com/hyperframes) by HeyGen — HTML-native video composition
- [GSAP](https://gsap.com) — the animation engine HyperFrames uses
- [FFmpeg](https://ffmpeg.org) — does all the heavy video lifting
- [NVIDIA Parakeet](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v2) / [Whisper](https://github.com/openai/whisper) — transcription
- [Zernio](https://zernio.com) — multi-platform social scheduling

## A note on what MaxShip is

[MaxShip](https://maxship.com) is a line of agent-native tools for one-person operators and small teams. The thesis: *it's not the agents — it's the ship.* This is the video editing ship. More are coming.
