# FlowBoard — VĖLIA LABS Production Guardrails

## 1. Core Characters on Google Flow (DO NOT SWAP FILENAMES)
- **Elena (Female Lead, 24yo):** `velia_lakecomo_euroglam_v5-32537b8c.jpg` — chestnut-brown hair (straight or natural curls), ice-blue almond eyes, small gold hoop earrings.
- **Luca (Male Lead 1, 26yo):** `velia_char2_male_lead_1-6eed275e.jpg` — **dark espresso-brown wavy hair + light stubble**, green-hazel eyes.
- **Lucas (Male Lead 2, 28yo):** `velia_char3_male_lead_2-7b4da8d9.jpg` — **golden-blonde/light-brown curly hair, clean-shaven**.
- **Clara (Older Lead, 68yo):** `velia_char4_older_lead-938c2018.jpg` — silver-white bob, emerald-green eyes, pearl studs.

## 2. Visual, Audio & Output Invariants
- **Frame:** Edge-to-edge full-bleed `1080x1920` (`9:16`, `24fps`). Zero black borders/film frames, zero `VELIA LABS` watermarks, zero hard subtitles, zero brand logos on outfits.
- **Live-Action Skin Realism (Video & Storyboard Prompts):** Always prepend the ARRI Alexa Mini LF raw-skin lock (`visible natural pores, realistic aging lines, fine vellus peach fuzz, organic subsurface scattering, zero airbrushing, zero CGI look`). Never use `doll-like`, `flawless`, `satin skin`, `porcelain`, `85mm`, `35mm film`, or `Kodak Portra 400` in video prompts (they trigger waxy CGI skin or black film borders).
- **Audio:** Clear spoken English dialogue + realistic ambient foley ONLY — **strictly NO background music, NO score, NO piano**.
- **Final Delivery:** Upscale approved clips to `1080p` on Google Flow, master with FFmpeg at `-crf 16` (`< 100 MB`), inspect the entire final master via `read_file`, and embed the playable video directly in chat.

## 3. Google Flow & Browser Operational Guardrails
- **Profile:** Chrome profile `Veo3veo_ A Minh 2`. Never pass `bringToFront: true` on `select_page`.
- **Anti-Bot Protection:** Always enter prompts with `type_text` (never `fill`), submit **one video generation at a time**, and verify the exact `"Thành phần"` chip count before submitting (`multiselectable` listboxes pre-select item #1).
- **Single-Setup Rule:** Never attach ingredients from two different cars/locations into a single generation (prevents cross-scene character bleed).
- **Downloads Cleanup:** After mastering, recycle **ONLY** raw Veo3 segment `.mp4` files in `C:\Users\Welcome to Windows11\Downloads` (`SendToRecycleBin`). Never delete `final_*`, non-Veo3 files, or files inside `d:\FlowBoard\`.
