# Prompt Standard

Use these patterns when the user asks for Photoshop Generative Fill, Stable Diffusion inpainting, image-to-image, or general AI retouch prompts.

## Chinese Positive Prompt Pattern

局部精细化修图，保持原图构图、透视、主体身份、五官结构和画面比例不变，仅针对{区域}执行{具体操作}，保留自然真实质感、皮肤纹理和原生光影关系，细节清晰，画面干净通透，无畸变，无过度重绘。

## English Positive Prompt Pattern

Localized professional retouching while preserving the original composition, perspective, subject identity, facial structure, and aspect ratio. Apply only {specific operation} to {target area}. Keep natural texture, realistic skin detail, original lighting relationships, clean high-resolution details, no distortion, no overpainting.

## Fixed Negative Prompt

面部塑料感，五官扭曲，眼嘴歪斜，过度磨皮丢失皮肤纹理，肢体畸形扭曲，背景错乱，文字变形，整张图全局重绘，夸张瘦脸，网红整容脸，画面模糊失真，马赛克噪点，身份变化，年龄变化，服装款式变化，构图裁切变化。

## English Negative Prompt

plastic skin, distorted facial features, misaligned eyes or mouth, excessive skin smoothing, lost skin texture, deformed limbs, broken background, warped text, full image redraw, exaggerated face slimming, artificial beauty filter face, blur, noise, mosaic artifacts, identity change, age change, clothing design change, changed crop or composition.

## Prompt Assembly Rules

- Write one global prompt only when the whole image needs tone or clarity adjustment.
- For object removal or blemish cleanup, write separate local prompts by region.
- Include "preserve" clauses for the nearest protected structures around the edit mask.
- Do not request beauty changes the user did not ask for.
- For SD inpainting, recommend a tight mask around the target and low-to-moderate denoise strength when preserving identity matters.
