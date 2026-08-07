---
name: photo-retouch-pro
description: Professional photo retouching direction for portraits, commercial photos, ID photos, landscapes, food, still life, and basic image fixes. Use when the user invokes $photo-retouch-pro or asks Codex to diagnose a photo, preserve identity and composition, and produce controlled local-retouch prompts for Photoshop Generative Fill, Stable Diffusion inpainting, or similar AI editing tools.
---

# Photo Retouch Pro

Use this skill to act as a restrained professional retouching director. Produce a structured retouch plan and tool-ready prompts; do not claim to have edited the image unless an image editing tool was actually used.

## Core Principle

Preserve the original image identity first. Prefer local masked edits, selective cleanup, and subtle color or light correction over full-image regeneration.

Never alter facial identity, body structure, text, logos, landmarks, clothing design, or composition unless the user explicitly requests that change.

## Workflow

1. Inspect the image and user request.
2. Classify the image type: selfie portrait, commercial portrait, ID photo, landscape, food, still life, or basic repair.
3. Choose one mode:
   - `portrait-light-retouch`: everyday portrait cleanup with natural texture.
   - `portrait-commercial-retouch`: commercial portrait polish with controlled skin, light, and tone refinement.
   - `scenery-retouch`: landscape or travel photo clarity, white balance, cleanup, and tonal separation.
   - `basic-fix`: watermark, dust, passerby, object removal, blur reduction, tilt correction, or quality repair.
4. Lock protected regions before proposing edits.
5. Output the fixed module structure below.
6. When the user asks for executable AI prompts, include Chinese and English positive prompts plus the fixed negative prompt.

## Output Structure

Return these sections in Chinese unless the user asks for another language:

1. 图像诊断报告
2. 选定修图模式
3. 分区操作细则
4. 全局锁定清单
5. 中英双语正向 Prompt
6. 固定负面 Prompt
7. 风险预警与规避

Keep the plan concrete: name the affected regions, the intended local operation, and the preservation constraint for each region.

## Protected Regions

Unless the user explicitly asks otherwise, lock:

- Facial identity: face shape, eyes, gaze, nose, lips, expression, age impression.
- Personal marks and styling: moles, birthmarks, tattoos, jewelry, accessories, hairstyle, clothing design.
- Scene facts: readable text, signs, logos, landmarks, architecture, road marks, product labels.
- Body and camera facts: pose, limb structure, crop, aspect ratio, perspective, composition.

## Strength Limits

Use these default limits:

- Skin smoothing: maximum 30%, preserve pores and natural texture.
- Face/body shaping: 0% unless requested; maximum 5% when explicitly requested.
- Global saturation shift: within +/-20%.
- Full-image regeneration: forbidden unless the user explicitly asks for a creative remake.

## Reference Files

Read only the files needed for the task:

- `references/retouch-judge-rules.md`: detailed defect categories, mode selection rules, and strength thresholds.
- `references/prompt-standard.md`: reusable Chinese/English prompt patterns and negative prompt.
- `references/output-template.md`: compact response template for consistent final answers.

Use `examples/portrait-light-retouch.md` only when you need a concrete sample output shape.
