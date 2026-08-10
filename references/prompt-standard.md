# Prompt Standard

Use these patterns for AI image editing, Photoshop Generative Fill, Stable Diffusion inpainting, or image-to-image workflows.

## Prompt Assembly

Specify five things:

1. aesthetic intent;
2. primary subject and desired visual priority;
3. local light, color, texture, and cleanup operations;
4. protected identity and scene facts;
5. intensity: `natural-clean`, `visible-polish`, `commercial-impact`, or `impact-plus`.

Avoid vague prompts that only say “enhance quality”, “make beautiful”, or “slightly optimize”. For `visible-polish`, explicitly request subject separation, controlled background competition, coherent color, and material-specific texture. For `impact-plus`, explicitly request a two-pass edit, 0.35-0.65EV local subject lift or equivalent contrast, 15-30% background suppression, and 10-25% selective subject color/texture enhancement.

## Chinese Pattern

对原图进行{强度档位}专业精修，审美目标为“{审美目标}”。保持{身份、构图、文字和场景锁定项}不变。让{主体}成为第一视觉焦点：针对{区域}进行{曝光与光影操作}，针对{区域}进行{颜色与肤色/食材色操作}，针对{区域}增强{材质纹理}，并通过{背景降权或清理操作}减少视觉干扰。保持真实光线方向、自然质感和清晰边缘，成片在缩略图尺寸即可看出层次、色彩和主体表现的提升，无身份变化，无结构重绘。

## English Pattern

Apply a professional {intensity level} retouch with the aesthetic goal: “{aesthetic intent}.” Preserve {identity, composition, text, and scene facts}. Make {primary subject} the first visual anchor. Apply {light and exposure operation} to {target area}, {color or skin/food color operation} to {target area}, and material-specific texture refinement to {target area}. Reduce visual competition through {background control or cleanup}. Preserve realistic light direction, natural texture, and clean edges. The improvement in hierarchy, color, and subject presence should be visible at thumbnail size, with no identity change or structural redraw.

## Local Inpainting Pattern

Chinese:

仅编辑蒙版区域中的{目标}，执行{操作}。严格保留蒙版边缘附近的{五官、肢体、文字、建筑、食材或产品结构}，匹配原始透视、光线方向、景深、颗粒和材质，边缘自然，无重复纹理，无新增物体。

English:

Edit only {target} inside the mask and apply {operation}. Strictly preserve nearby {facial features, limbs, text, architecture, ingredients, or product structure}. Match the original perspective, light direction, depth of field, grain, and material. Natural edges, no repeated texture, no added objects.

## Fixed Negative Prompt

中文：

面部塑料感，五官扭曲，眼嘴歪斜，过度磨皮，皮肤纹理丢失，假白肤色，肢体畸形，手指错误，身体比例变化，背景错乱，文字变形，标志变化，食材变化，产品结构变化，整图重绘，夸张瘦脸，网红滤镜脸，HDR光晕，过度锐化，放射性高饱和色，死黑阴影，高光溢出，抠图亮边，重复纹理，模糊，噪点，马赛克，身份变化，年龄变化，服装款式变化，构图裁切变化。

English:

plastic skin, distorted facial features, misaligned eyes or mouth, excessive skin smoothing, lost skin texture, unnaturally pale skin, deformed limbs, incorrect fingers, changed body proportions, broken background, warped text, changed logos, changed ingredients, changed product structure, full image redraw, exaggerated face slimming, artificial beauty-filter face, HDR halos, oversharpening, radioactive saturation, crushed shadows, clipped highlights, cutout halo, repeated texture, blur, noise, mosaic artifacts, identity change, age change, clothing design change, changed crop or composition.

## Tool Guidance

- Use separate masks for subject, skin, clothing, hero food, background, and cleanup targets.
- Keep denoise low to moderate when identity or text must be preserved.
- Do not include readable text inside a generative mask unless the user asks to replace it.
- Use deterministic color and tone tools for global grading; reserve generation for repairs or explicit creative changes.
