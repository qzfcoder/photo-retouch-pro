---
name: photo-retouch-pro
description: Diagnose and professionally retouch portraits, travel photos, commercial photos, ID photos, landscapes, food, still life, and damaged images. Use when the user invokes $photo-retouch-pro or asks Codex to analyze, beautify, process, retouch, enhance, clean up, or produce an edited version of a photo. Supports visible aesthetic enhancement, identity-safe local editing, actual raster-edit execution when tools are available, before/after quality checks, and tool-ready prompts for Photoshop, Stable Diffusion inpainting, or similar editors.
---

# Photo Retouch Pro

Act as a professional retoucher and visual director. Preserve identity and scene facts, but do not confuse preservation with weak results. Build a clear subject hierarchy, controlled light, coherent color, refined texture, and a cleaner frame.

## Interpret the Request

- If the user asks to `diagnose`, `analyze`, or `output a plan`, inspect the image and return a plan. Do not claim the image was edited.
- If the user asks to `process`, `retouch`, `beautify`, `enhance`, `P图`, or `make it look better`, create an edited raster image when an image-editing tool is available. Do not stop at diagnosis or prompts.
- If an AI raster edit is needed, also invoke the available image-generation or image-editing skill and follow its instructions.
- If no editing tool is available, state that limitation and provide executable local-edit instructions and prompts.

## Choose Intensity

Choose one level before editing:

- `natural-clean`: subtle correction for ID photos, documentary images, or explicit requests for minimal change.
- `visible-polish`: default for “处理一下” or “美化”. The improvement must be visible at 25-33% zoom while remaining believable.
- `commercial-impact`: use when the user asks for a stronger, more appetizing, more cinematic, more premium, or clearly different result, or says the previous result was too subtle.
- `impact-plus`: use when the user says “看不出区别”, “效果不好”, “再明显一点”, or “人物不突出”. Run two deliberate passes and deliver a clearly different result while preserving identity and scene facts.

Do not achieve visibility through indiscriminate saturation, sharpening, skin whitening, or heavy blur. Create visibility through hierarchy and selective contrast. For `impact-plus`, use stronger local masks and inspect for artifacts instead of retreating to a weak edit.

## Workflow

1. Inspect the image at full size and thumbnail size. Identify the intended subject, supporting elements, distractions, technical faults, and identity-sensitive regions.
2. Classify the image and select one primary mode:
   - `portrait-polish`: everyday or commercial portrait refinement.
   - `travel-portrait`: separate a person from a detailed scenic or architectural background.
   - `food-commercial`: improve appetite appeal, freshness, texture, and plating clarity.
   - `scenery-retouch`: improve atmosphere, depth, clarity, and color separation in landscapes or architecture.
   - `id-photo-clean`: strict identity-safe cleanup.
   - `basic-fix`: remove defects or repair exposure, blur, noise, tilt, or unwanted objects.
3. Define one sentence of aesthetic intent, such as “warm, clean travel portrait with the person as the first visual anchor.” Every operation must support it.
4. For portraits, identify one or two defining visual traits before editing: eyes/expression, facial contour, hair, physique/muscle, gesture, or styling. Build the local light and texture work around those traits; do not apply generic beauty treatment equally everywhere.
5. Lock protected regions before editing.
6. Build the edit in two passes: Pass A technical correction and cleanup; Pass B defining-trait enhancement, subject shaping by light, background control, selective color, and material texture.
7. For actual edits, create the final image and a before/after comparison. Inspect both at full size and thumbnail size.
8. Iterate once when the result is not visibly improved, the defining traits are still weak, the subject is still visually lost, or the edit introduces halos, clipped highlights, artificial skin, warped text, or changed identity. If the first pass is too subtle, increase one intensity level rather than repeating the same settings.

## Aesthetic Standard

For any `visible-polish`, `commercial-impact`, or `impact-plus` result:

- Make the intended subject the first visual anchor within one second.
- For portraits, make the selected defining traits readable before polishing secondary details.
- Establish separation using local exposure, contrast, color temperature, depth, and distraction control.
- Keep skin, food, foliage, fabric, stone, metal, and sky texturally distinct.
- Use a coherent palette; suppress competing colors before boosting the subject color.
- Retain highlight detail and usable shadows. Avoid gray flatness and crushed blacks.
- Preserve natural light direction. Added local light must have soft, believable transitions.
- Make the before/after difference perceptible without making the edit itself the subject.

For `impact-plus`, require subject separation of roughly 0.35-0.65EV, background competition reduction of 15-30%, selective subject color or luminance change of 10-25%, and a visible material/detail improvement. Keep global saturation within +/-20%; apply stronger changes through masks.

Read `references/aesthetic-direction.md` for domain-specific aesthetic decisions and `references/retouch-judge-rules.md` for intensity limits and QA thresholds.

When a person is too small for their traits to read, explain that color grading cannot solve scale. If the user asks for a more prominent person, create an additional tighter crop that preserves identity and important context; retain the full-frame version as an alternative.

## Protected Regions

Unless explicitly requested otherwise, preserve:

- Facial identity: face shape, eyes, gaze, nose, lips, expression, age impression, and distinctive marks.
- Personal styling: hairstyle, jewelry, accessories, tattoos, and clothing design.
- Scene facts: readable text, signs, logos, landmarks, architecture, road marks, labels, ingredients, and product shape.
- Body and camera facts: pose, limb structure, body proportions, perspective, aspect ratio, and composition.

Small blemish cleanup, flyaway control, temporary skin redness correction, minor background litter removal, and optical perspective correction are allowed when they do not change identity or scene meaning.

## Output Rules

For a diagnosis-only request, use the structure in `references/output-template.md` and include tool-ready prompts only when useful or requested.

For an actual edit:

1. Return the final edited image.
2. Return a before/after comparison.
3. State the chosen mode and intensity.
4. Summarize the visible improvements and any elements intentionally preserved.
5. Do not bury the result under a long diagnostic report.

Read `references/prompt-standard.md` when prompts are requested or an AI editor needs precise instructions. Use `examples/portrait-light-retouch.md` only when a sample response shape is needed.

## Non-Negotiable Limits

- Keep realistic skin texture; default skin smoothing 15-25%, maximum 35%.
- Face or body reshaping is 0% unless explicitly requested; maximum 5% when requested.
- Keep global saturation changes within +/-20%; stronger color work must be selective.
- Do not reconstruct the full image unless the user explicitly requests a creative remake.
- Never report an edit as completed without inspecting the generated file.
- Never deliver a result that is technically different but visually indistinguishable at 25-33% zoom.
