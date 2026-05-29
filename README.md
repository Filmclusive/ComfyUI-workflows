# ComfyUI Workflows (Filmclusive)

A small, curated set of ComfyUI workflow JSONs geared toward fast iteration on:

- Text → Image
- Image → Image (single + dual reference)
- Image → Video (animate / capture motion)
- Video → Video (character replace / photo reference)
- Text → Video (+ optional audio)
- Video → Image
- Image upscaling / enhancement

All workflows live in `Workflows/` and are meant to be loaded directly in ComfyUI.

## Attribution & provenance (important)

These workflows are **not** “from-scratch originals”.

- Many are **based on ComfyUI’s original workflow templates** and/or popular community workflows.
- We keep the structure we like, then add a small Filmclusive-specific tail (save/log nodes) so outputs land with consistent naming and shot metadata.
- Any creator/org references that exist *inside* the workflow JSON notes are preserved and called out below.

If you’re the original author of a template/workflow and want attribution adjusted, open an issue/PR.

---

## Quick start

1. Install / update **ComfyUI** (latest stable recommended).
2. Copy the workflows from `Workflows/` into your preferred folder (or keep them here).
3. In ComfyUI: `Load` → select the `.json` workflow.
4. Download the required models into the correct `ComfyUI/models/...` subfolders (see each workflow’s **Models** section).
5. Set your inputs (prompt, reference image(s), video, etc.) and queue a run.

Tip: Many of these workflows use **Subgraphs**. If you see a Subgraph node, click its top-right icon to open and edit internals.

---

## Filmclusive tail nodes (what we changed)

Most workflows end with one of these Filmclusive-specific nodes:

- `FilmclusiveSaveImage`
- `FilmclusiveSaveVideo`
- `FilmclusiveShotLogger` (in shotlist-style video workflows)

These nodes exist primarily to enforce **consistent file naming**. For example, `FilmclusiveSaveImage` typically stores four fields:

- `project`
- `scene_1`
- `shot_A`
- `render`

Treat everything upstream as “template/community workflow logic”, and the Filmclusive nodes as a thin, last-step wrapper.

---

## Folder layout (models)

These workflows expect the usual ComfyUI model folders (names can vary by install, but the idea is consistent):

```
ComfyUI/
  models/
    diffusion_models/
    text_encoders/
    vae/
    loras/
    upscale_models/
```

If you keep models elsewhere, use your model-manager / path config accordingly.

---

## Workflows

### 1) Text → Image (Z-Image Turbo)

- File: `Workflows/Filmclusive-Text-to-image-final-clean.json`
- Use when: You want a fast text-to-image baseline (plus optional style LoRA).
- Inputs: Prompt (and whatever style controls you enable inside the workflow).
- Output: Generated images via the workflow’s save node(s).

**Models**
- Text encoder: `qwen_3_4b.safetensors` (place under `models/text_encoders/`)
- Diffusion: `z_image_turbo_bf16.safetensors` (place under `models/diffusion_models/`)
- LoRA (optional): `pixel_art_style_z_image_turbo.safetensors` (place under `models/loras/`)
- VAE: as referenced by the workflow (see workflow note for source)

**Upstream references found inside the workflow**
- `Comfy-Org` (workflow templates + repackaged model splits)
- `tarn59` (pixel art style LoRA)

---

### 2) Single Image → Image (Edit)

- File: `Workflows/Filmclusive-single-image-edit-FINAL_CLEAN.json`
- Use when: You have an input image and want an edit/variation guided by a prompt.
- Inputs: Source image + prompt.
- Output: Edited image(s).

Notes
- Keep denoise conservative for “editing” rather than “reimagining”.

**Upstream references found inside the workflow**
- `Comfy-Org`
- `comfyanonymous` (ComfyUI upstream / issue tracker)
- `black-forest-labs` (FLUX.2)
- `ByteZSzn` (Flux.2 Turbo LoRA for ComfyUI)

---

### 3) Single Image → Image (Reference)

- File: `Workflows/Filmclusive-single-image-ref-flux2_dev.json`
- Use when: You want an output that stays close to a single reference image.
- Inputs: Reference image + prompt (caption-style prompts often work best).
- Output: Image variations strongly anchored to the reference.

Notes
- This workflow references FLUX.2-related assets (see note inside the workflow for model links).

**Upstream references found inside the workflow**
- `Comfy-Org`
- `comfyanonymous`
- `black-forest-labs`
- `ByteZSzn`

---

### 4) Dual Image → Image (Dual Option)

- File: `Workflows/Filmclusive_Dual_image2Image-Dual-Option-FINAL-CLEAN.json`
- Use when: You want to guide generation using *two* images (e.g., subject + style / subject + environment).
- Inputs: Ref image A, ref image B, prompt.
- Output: Image(s) combining both references.

**Models (local)**
- Text encoder: `qwen_3_4b.safetensors`
- Diffusion: `flux-2-klein-base-4b-fp8.safetensors`
- VAE: `flux2-vae.safetensors`

Notes
- Uses Subgraphs: open the subgraph to tune how each reference is mixed.

**Upstream references found inside the workflow**
- `Comfy-Org`
- `comfyanonymous`
- `black-forest-labs`

---

### 5) Image + Text → Image (Dual → Single)

- File: `Workflows/Filmclsuive-Image+Text2Image_dual2single.json`
- Use when: You want a combined flow that can operate as dual-ref or collapse to a single-ref pipeline.
- Inputs: Prompt + one or two reference images (depending on how you wire/enable nodes).
- Output: Image(s).

Notes
- Workflow note includes a FLUX.2 reference and a Subgraph guide.

**Upstream references found inside the workflow**
- `Comfy-Org`
- `comfyanonymous`
- `black-forest-labs`
- `ByteZSzn`

---

### 6) Image → Video (Animate, “Capture Motion”)

- File: `Workflows/Filmclusive-CaptureMotion-AnimateImage-FINAL-Clean.json`
- Use when: You want to animate a still image with motion and temporal coherence controls.
- Inputs: Source image + prompt (and motion settings inside the workflow).
- Output: Video sequence.

**Models**
- WAN 2.2 Animate (fp8 scaled): `Kijai/WanVideo_comfy_fp8_scaled` (Wan22Animate)
- Text encoder: `umt5-xxl-enc-bf16.safetensors`
- LoRAs (optional):
  - `Lightx2v`
  - `WanAnimate_relight_lora_fp16.safetensors`
- VAE: as referenced in the workflow note

Notes
- This workflow is fairly “node-dense”; start by changing only prompt + input image, then iterate.

**Upstream references found inside the workflow**
- `Kijai` (WAN video comfy repacks / fp8 scaled variants and related assets)

---

### 7) Image Reference → Video Reference (WAN 2.2 Animate)

- File: `Workflows/Filmclusive-ImageRef2VideoRef-WAN2.2 Animate.json`
- Use when: You want a video that remains anchored to an input reference image, with controllable motion.
- Inputs: Reference image + prompt.
- Output: Video.

**Models**
- Same WAN 2.2 Animate model set as the “Capture Motion” workflow (see above).

**Upstream references found inside the workflow**
- `Kijai`

---

### 8) Video → Image (WAN 2.2 Animate, reference image)

- File: `Workflows/Filmclusive-video2Image-WAN2.2 Animate Reference Image.json`
- Use when: You want to pull an image/frames from a video with WAN 2.2 Animate-style conditioning (e.g., stylize a key frame).
- Inputs: Video + (optional) reference image + prompt.
- Output: Image(s).

**Models**
- Same WAN 2.2 Animate model set as the “Capture Motion” workflow (see above).

**Upstream references found inside the workflow**
- `Kijai`

---

### 9) Video → Video (Character Replace)

- File: `Workflows/Filmclusive-Video2Video_Character-Replace-FINAL.json`
- Use when: You want to replace/retarget a character in an existing video using reference image(s).
- Inputs:
  - Video input
  - Ref 1: character image (clean background recommended)
  - Ref 2 (optional): face image to boost face fidelity
  - Prompt
- Output: Video with the character replaced/retargeted.

Practical tips (from the workflow note)
- Best results when the pose in Ref 1 matches the first frame pose of the video.

**Model sources**
- MoCha project links (for context and references):
  - `Orange-3DV-Team/MoCha`
- WAN/MoCha repackaged weights:
  - `Kijai/WanVideo_comfy`
  - `Kijai/WanVideo_comfy_fp8_scaled` (MoCha fp8 scaled weights)

**Upstream references found inside the workflow**
- `Orange-3DV-Team` (MoCha)
- `Kijai`

---

### 10) Video → Video (Photo Reference, MoCha, Shotlist variant)

- File: `Workflows/Filmclusive-Video2Video_PhotoRef-wan_2_1_14B_MoCha-SHOTLIST_v1.5.json`
- Use when: You want a photo-reference driven video-to-video transformation, with a “shotlist” oriented layout.
- Inputs: Video + Ref image(s) + prompt (shot-by-shot prompting/controls live inside the subgraph).
- Output: Video.

Notes
- Ref 2 is optional (face booster).
- Uses Subgraphs heavily: open subgraphs to edit shotlist/prompt blocks.

**Upstream references found inside the workflow**
- `Orange-3DV-Team`
- `Kijai`

---

### 11) Text → Video (+ Audio) (LTX)

- File: `Workflows/Filmclusive-text2video+Audio_ltx2-FINAL_CLEAN.json`
- Use when: You want text-to-video generation with an audio-aware layout (audio may be optional depending on your installed nodes).
- Inputs: Prompt (+ optional audio inputs depending on node availability).
- Output: Video.

Notes
- The workflow note includes model references for LTX v2.

**Upstream references found inside the workflow**
- `Comfy-Org` (templates / repackaged splits)
- `Lightricks` (LTX model org)
- `comfyanonymous` (ComfyUI upstream / issue tracker)

---

### 12) Image → Video (Single image to video)

- File: `Workflows/Filmclusive-single-image-to-video-FINAL CLEAN.json`
- Use when: You want a lightweight “one image in, video out” path (simpler than the large WAN subgraph setups).
- Inputs: Source image + prompt.
- Output: Video.

**Upstream references found inside the workflow**
- `Comfy-Org`

---

### 13) Text → Video (WAN 2.1 VACE + optional CausVid LoRA)

- File: `Workflows/Filmclusive-video_wan_vace_flf2v-FINAL_CLEAN.json`
- Use when: You want WAN 2.1 VACE text-to-video with a speed/quality switch via LoRA.
- Inputs: Prompt + VACE parameters (steps/cfg/etc).
- Output: Video.

**Models**
- Diffusion:
  - `wan2.1_vace_14B_fp16.safetensors` (supports 480p + 720p)
  - `wan2.1_vace_1.3B_fp16.safetensors` (480p only)
- LoRA (optional speed-up): `Wan21_CausVid_14B_T2V_lora_rank32.safetensors`

Suggested settings (from the workflow note)
- Default: `steps=20`, `cfg=6.0`
- With CausVid LoRA enabled: `steps=2–4`, `cfg=1.0`
- Try LoRA strength around `0.3–0.7`

Performance note (example)
- On an RTX 4090, 81 frames @ 720p can be ~40 minutes without the LoRA; ~4 minutes with CausVid LoRA (your hardware/settings will vary).

**Upstream references found inside the workflow**
- `Comfy-Org` (WAN repackaged splits)
- `Wan-AI` (VACE original model org)
- `Kijai` (CausVid LoRAs + WAN comfy repacks)

---

### 14) Upscaler / Enhance (Z-Image Turbo + ESRGAN)

- File: `Workflows/Filmclusive_upscaler-z-image-FINAL-CLEAN.json`
- Use when: You want to upscale and optionally add controlled “creative” detail.
- Inputs: Image + prompt/caption (caption helps when denoise is higher).
- Output: Upscaled/enhanced image(s).

**Models**
- Diffusion: `z_image_turbo_bf16.safetensors`
- Text encoder: `qwen_3_4b.safetensors`
- VAE: `ae.safetensors`
- Upscale model: `RealESRGAN_x4plus.safetensors`

Denoise guidance (from the workflow note)
- `0.15–0.25`: subtle creativity (stays close to input)
- `0.25–0.35`: higher creativity (more reinterpretation)
- `> 0.35`: can introduce artifacts; use a detailed caption-style prompt to maintain coherence

**Upstream references found inside the workflow**
- `Comfy-Org`
- `comfyanonymous`

---

## Troubleshooting

- If a workflow fails to run:
  - Update ComfyUI and relevant custom nodes.
  - Confirm all referenced models exist in the correct `models/*` subfolders.
  - Open the workflow note inside ComfyUI (MarkdownNote nodes often include the exact model links).
- If you see “missing node type” errors:
  - You’re missing a custom node pack used by the workflow. Install the pack, then reload ComfyUI and re-open the workflow.

---

## Repo conventions

- Workflows are stored as plain JSON for easy diffing, sharing, and reloading.
- “FINAL” / “FINAL_CLEAN” filenames indicate the workflow is intended to be stable and presentable.
