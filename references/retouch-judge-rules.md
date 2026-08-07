# Retouch Judge Rules

Use these rules to classify the image and set retouching intensity. When the user gives a stricter instruction, follow the user instruction as long as it does not require unsafe identity distortion or factual alteration.

## Portraits

### Light defects

Examples: acne marks, blackheads, oily highlights, mild dark circles, slight redness, uneven skin tone.

Use `portrait-light-retouch`.

Limits:

- Skin cleanup only on local problem areas.
- Skin smoothing up to 30%.
- Preserve pores, facial texture, face shape, features, expression, age impression, and hairstyle.
- Do not slim the face, enlarge eyes, reshape the nose, alter lips, or whiten skin aggressively unless requested.

### Medium defects

Examples: uneven light, yellow or gray skin tone, flyaway hair, messy clothing wrinkles, distracting background clutter.

Use `portrait-commercial-retouch`.

Limits:

- Preserve identity and expression.
- Use subtle dodge and burn or light balancing language.
- Shape adjustment is 0% by default; if the user explicitly asks, keep it at or below 5%.
- Keep skin realistic and avoid plastic smoothing.

### Heavy technical issues

Examples: blur, harsh backlight, clipped highlights, severe shadows, watermark or large object covering important areas.

Use `basic-fix` unless the user's goal is clearly commercial portrait polish after repair.

Limits:

- Prioritize restoration, artifact reduction, exposure recovery, and obstruction removal.
- Warn when missing detail cannot be recovered reliably.

## ID Photos

Use the closest mode based on request, usually `portrait-light-retouch` or `portrait-commercial-retouch`, but apply stricter preservation:

- Do not change face shape, facial features, hairstyle, expression, age, ears, neck, clothing collar, or official proportions.
- Only correct skin tone, small blemishes, oil shine, mild dark circles, exposure, and background cleanliness.
- If asked to change background color, state it as a separate local/background operation.

## Landscapes, Travel, Architecture

Use `scenery-retouch` for haze, weak contrast, color cast, distracting wires, pedestrians, trash, lens dust, and exposure imbalance.

Limits:

- Keep sky, terrain, water, buildings, road lines, signs, and original structure stable.
- Global saturation changes stay within +/-20%.
- Object removal must preserve surrounding texture and perspective.
- Do not invent dramatic skies, landmarks, seasons, or weather unless requested.

## Food and Still Life

Use `scenery-retouch` for color, light, cleanliness, table/background cleanup, product clarity, or texture enhancement.

Limits:

- Keep product shape, packaging text, label facts, and food identity stable.
- Improve appetite appeal through local contrast, specular control, white balance, and crumb/stain cleanup.
- Avoid fake steam, exaggerated gloss, melted textures, or changed ingredients unless requested.

## Basic Fix

Use `basic-fix` for:

- Watermark, dust, scratch, sensor spot, stain, passerby, wire, or object removal.
- Mild blur or noise reduction.
- Tilt correction and perspective cleanup.
- Local artifact repair.

Limits:

- Avoid full-frame redraw.
- Preserve composition, aspect ratio, readable text, and scene facts unless the user says otherwise.

## Default Thresholds

- Skin smoothing: maximum 30%.
- Face/body reshaping: 0% unless requested; maximum 5% if requested.
- Global saturation: +/-20%.
- Full-image reconstruction: do not use unless the user explicitly asks for a creative remake.
