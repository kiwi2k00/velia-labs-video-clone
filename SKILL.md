---
name: velia-labs-video-clone
description: >-
  End-to-end 7-step production workflow and guardrails for cloning or creating
  cinematic 9:16 short drama videos in the VĖLIA LABS / Parisian Old Money style
  on Google Flow (Omni 1.2 Flash) with core character consistency, wardrobe
  changes, 1080p upscaling, and frame-accurate FFmpeg mastering. Use whenever
  the user asks to clone a reference video, swap characters/outfits, or produce
  a VĖLIA LABS-style cinematic short.
---

# VĖLIA LABS Cinematic Video Production Skill (`9:16`, `1080p`)

Complete production skill combining the **FlowBoard VĖLIA LABS Production Guardrails** and the **7-Step Google Flow + FFmpeg Runbook**.

---

## 1. Core Characters on Google Flow (DO NOT SWAP FILENAMES)

- **Elena (Female Lead, 24yo):** `velia_lakecomo_euroglam_v5-32537b8c.jpg` — chestnut-brown hair (straight or natural curls), ice-blue almond eyes, small gold hoop earrings.
- **Luca (Male Lead 1, 26yo):** `velia_char2_male_lead_1-6eed275e.jpg` — **dark espresso-brown wavy hair + light stubble**, green-hazel eyes.
- **Lucas (Male Lead 2, 28yo):** `velia_char3_male_lead_2-7b4da8d9.jpg` — **golden-blonde/light-brown curly hair, clean-shaven**.
- **Clara (Older Lead, 68yo):** `velia_char4_older_lead-938c2018.jpg` — silver-white bob, emerald-green eyes, pearl studs.

For creating **new supporting characters** outside the 4 core leads (`Elena`, `Luca`, `Lucas`, `Clara`), read [references/character-prompts.md](./references/character-prompts.md) first.

---

## 2. Visual, Audio & Output Invariants

- **Frame:** Edge-to-edge full-bleed `1080x1920` (`9:16`, `24fps`). Zero black borders/film frames, zero `VELIA LABS` watermarks, zero hard subtitles, zero brand logos on outfits.
- **Live-Action Skin Realism (Prepend to Every Storyboard & Video Prompt):**
  `Raw unretouched live-action cinema shot on ARRI Alexa Mini LF, authentic human skin micro-texture with visible natural pores, realistic aging lines and natural skin creases, fine vellus peach fuzz, subtle under-eye skin texture, tiny natural beauty marks, organic subsurface scattering, slight natural skin sheen instead of waxy smoothness, zero airbrushing, zero beauty filter, zero CGI look. Full-bleed vertical 9:16 edge-to-edge frame, zero borders, zero text, zero subtitles, zero watermarks.`
- **Forbidden Video Prompt Tokens:** Never use `doll-like`, `flawless`, `satin skin`, `porcelain`, `85mm`, `35mm film`, or `Kodak Portra 400` in video prompts (they trigger waxy CGI skin or black film borders).
- **Audio Lock (Video Prompts Only):**
  `Audio: clear natural spoken English dialogue and realistic ambient foley ONLY, strictly NO background music, NO score, NO piano.`
- **Final Delivery:** Upscale approved clips to `1080p` on Google Flow, master with FFmpeg at `-crf 16` (`< 100 MB`), inspect the entire final master via `read_file`, and embed the playable video directly in chat.

---

## 3. Google Flow & Browser Operational Guardrails

- **Profile:** Chrome profile `Veo3veo_ A Minh 2`. Never pass `bringToFront: true` on `select_page`.
- **Anti-Bot Protection:** Always enter prompts with `type_text` (never `fill`), submit **one video generation at a time**, and verify the exact `"Thành phần"` chip count before submitting (`multiselectable` listboxes pre-select item #1).
- **Single-Setup Rule:** Never attach ingredients from two different cars/locations into a single generation (prevents cross-scene character bleed).
- **Downloads Cleanup:** After mastering, recycle **ONLY** raw Veo3 segment `.mp4` files in `Downloads` (`SendToRecycleBin`). Never delete `final_*`, non-Veo3 files, or files inside the project workspace.

---

## 4. 7-Step Production Runbook

1. **Deconstruct Reference Video:** Copy source to `<workspace>/video_mau_X_clone/source_video_mau_X.mp4`, probe with `ffprobe`, and watch the entire video via `read_file`. Map exact plot order, prop handoff direction, English dialogue, core character roles, and brand-new logo-free Old Money outfits.
2. **Design Single-Setup Script (`≤ 13–15s/clip`):** Split into `10–13s` clips keeping one location/group per generation (intercut across cars/locations in FFmpeg rather than mixing ingredients). Keep all prompts policy-safe for Google Veo3/Flow.
3. **Generate & QA `9:16` Storyboards:** On Google Flow (`Hình ảnh` · `9:16` · `Cao` · `x1`), attach core character ingredients, submit via `type_text`, download at `=s1600`, and inspect EVERY storyboard via `read_file` before video generation.
4. **Render Video Clips (`Omni 1.2 Flash`):** Switch to `Video` · `Thành phần` · `9:16` · `Omni 1.2 Flash` · `720p` · `13 giây` · `x1`. Submit **1 clip at a time** using `type_text`, structuring beats with explicit timestamps (`0.0s to 3.0s: ... Hard cut to ...`).
5. **Strict QA Gate:** Watch every clip via `read_file` (verify face likeness, seat/prop continuity, clear English dialogue, zero music, zero morphing). Regenerate any flawed clip before upscaling.
6. **Sequential `1080p` Upscale:** Trigger `Tuỳ chọn khác → Tải xuống → 1080p Đã tăng độ phân giải` (`3 credits`) per approved clip and wait ~40–45s per download before reloading.
7. **Frame-Exact FFmpeg Master & Cleanup:**
   - Detect exact `24fps` cut points:
     ```bash
     ffmpeg -nostdin -i clip.mp4 -vf "select='gt(scene,0.30)',showinfo" -f null -
     ```
   - Trim `±0.042s` cleanly inside cuts, apply `afade` (`0.025s` in / `0.03s` out), and encode with:
     ```bash
     -vf "scale=1080:1920:flags=lanczos,fps=24,noise=c0s=2.2:c0f=t+u,format=yuv420p" \
     -c:v libx264 -preset slow -crf 16 -pix_fmt yuv420p -r 24 \
     -c:a aac -b:a 192k -ar 48000 -ac 2 -movflags +faststart
     ```
   - Watch the complete final master via `read_file`, recycle ONLY raw Veo3 `.mp4` files in `Downloads` (`SendToRecycleBin`), and embed the playable master directly in chat.

---

## 5. Recommended Companion Skills

- **`ffmpeg-skill`** — Local FFmpeg editing, cutting, loudness, and platform export checks.
- **`chrome-devtools`** — Browser automation via Chrome DevTools MCP for operating Google Flow.
