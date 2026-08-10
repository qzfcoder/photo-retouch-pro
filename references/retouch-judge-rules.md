# Retouch Judge Rules

Use these rules to select mode, intensity, and acceptance thresholds.

## Intensity Selection

### `natural-clean`

Use for ID photos, archival/documentary work, strict repair, or explicit “轻微调整”. Correct defects without changing the image's visual personality.

### `visible-polish`

Default for “处理一下”, “美化”, “精修”, or a general request to improve a photo. Require a visible hierarchy, color, light, and texture improvement at 25-33% zoom.

Typical operating ranges:

- subject exposure separation: about 0.2-0.5 EV;
- local shadow/highlight recovery: 10-30%;
- selective saturation or luminance: 5-20%;
- background competition reduction: 5-20%;
- texture/clarity: selective, normally 5-15%.

These are guides, not quotas. Use the minimum combination that achieves a clearly better result.

### `commercial-impact`

Use for “明显一点”, “更高级”, “更有食欲”, “更有氛围”, or when the previous result looked unchanged. Increase local contrast, palette separation, subject emphasis, cleanup, and finishing. Keep global saturation within +/-20%; use selective masks for stronger impact.

### `impact-plus`

Use after the user reports that the result is ineffective or indistinguishable. This is the default correction level for a second attempt after a weak edit.

- Run a base correction pass and a separate impact pass.
- Lift the main subject about 0.35-0.65EV or create equivalent local contrast separation.
- Reduce competing background luminance, saturation, or microcontrast by 15-30%.
- Increase one or two subject-specific color or material cues by 10-25%.
- Keep skin smoothing at or below 25% and never use face/body reshaping to create visibility.
- Reject any result that is merely more saturated, sharper, or warmer without clearer subject hierarchy.

## Portraits

Use `portrait-polish` for selfies and commercial portraits. Use `travel-portrait` when the environment is important but competes with the person.

- Identify and state one or two defining traits before applying corrections.
- Prioritize local feature hierarchy: eyes/expression for close portraits, hair and silhouette for medium portraits, physique/gesture for fitness portraits, and crop/subject scale for distant travel portraits.
- Correct skin color contamination and uneven light before smoothing.
- Skin smoothing defaults to 15-25% and must preserve pores; maximum 35%.
- Keep identity, expression, permanent marks, hairstyle, and body structure.
- Face/body shaping is 0% unless requested, maximum 5% when requested.
- Control white clothing highlights and recover dark hair or black clothing detail.
- Reduce background competition without artificial cutout blur.

When a face is too small for reliable reconstruction, edit exposure and color only. Do not hallucinate facial detail.

When the user says the person is not prominent and the person occupies less than roughly 35% of frame height, a tighter crop is allowed and recommended. Deliver both the context-preserving full frame and the tighter crop when practical.

## Food And Still Life

Use `food-commercial`.

- Make the hero ingredient visually dominant through local light, contrast, color, and texture.
- Preserve ingredients, portion, doneness, plating, packaging, and label facts.
- Strengthen real moisture and specular highlights without fake steam or painted gloss.
- Clean crumbs, stains, fingerprints, and distracting reflections when safe.
- For a stronger request, prefer selective food enhancement plus background suppression over a global saturation boost.

Reject results where the dish looks structurally unchanged but only the whole frame became warmer or sharper.

## Landscapes, Travel, And Architecture

Use `scenery-retouch` when no person is the primary subject.

- Preserve sky, terrain, water, buildings, signs, roads, and original weather facts.
- Global saturation remains within +/-20%.
- Apply dehaze and clarity by depth plane; avoid halos and crunchy foliage.
- Object removal must preserve surrounding texture and perspective.
- Do not invent a dramatic sky, season, landmark, or weather unless requested.

## ID Photos

Use `id-photo-clean` and `natural-clean`.

- Preserve facial features, proportions, ears, hairstyle, expression, age, neck, collar, and official framing.
- Correct only temporary blemishes, oil shine, mild dark circles, exposure, white balance, and background cleanliness.

## Basic Fix

Use `basic-fix` for dust, scratches, sensor spots, stains, passersby, wires, mild blur/noise, tilt, perspective, or unwanted objects.

- Avoid full-frame redraw.
- Warn when missing detail cannot be recovered reliably.
- Preserve readable text and neighboring structures around inpaint masks.

## Acceptance Gate

An actual edit passes only when:

- the requested subject is easier to see and read;
- the difference is visible at 25-33% zoom for `visible-polish`, `commercial-impact`, or `impact-plus`;
- skin and materials retain believable texture;
- highlights are not clipped and shadows are not needlessly crushed;
- text, logos, identity, limbs, ingredients, and scene facts remain intact;
- no obvious halos, mask seams, repeated texture, or AI reconstruction artifacts are present.
- for portraits, at least one selected defining trait is more readable without changing identity or geometry;

If it fails, revise once at the next intensity level. For `impact-plus`, a result that remains close to the before image is a failed result even when no artifact is present.
