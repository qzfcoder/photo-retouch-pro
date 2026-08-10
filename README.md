# photo-retouch-pro

`photo-retouch-pro` is a Codex Skill for professional photo diagnosis and actual raster retouching. It aims for a visible, finished-image improvement while preserving identity, body structure, readable text, products, ingredients, architecture, and other scene facts.

The Skill no longer treats “preserve the original” as “keep the result nearly unchanged.” It builds improvement through subject hierarchy, controlled light, coherent color, material-specific texture, and background distraction control.

## What It Supports

- Portraits and travel portraits: skin-color correction, facial light, clothing detail, subject separation, and background control.
- Food and still life: appetite appeal, ingredient separation, realistic gloss, texture, cleanup, and commercial emphasis.
- Landscapes and architecture: atmosphere, depth, white balance, material clarity, and distraction cleanup.
- ID photos: strict identity-safe exposure, skin, and background cleanup.
- Basic repair: dust, scratches, stains, passersby, wires, mild blur/noise, tilt, and perspective.

## Four Strength Levels

- `natural-clean`: subtle, factual cleanup for ID, documentary, and strict repair work.
- `visible-polish`: default for “处理一下” and “美化”; the improvement must be visible at 25-33% zoom.
- `commercial-impact`: stronger subject emphasis, palette separation, texture, and cleanup for “明显一点”, food advertising, premium, or cinematic requests.
- `impact-plus`: second-pass strong edit for “看不出区别”, “效果不好”, “人物不突出”, or “再明显一点”. Uses a base pass plus an impact pass.

Visibility comes from selective hierarchy and local control, not indiscriminate saturation, sharpening, skin whitening, or blur.

For portraits, the Skill first selects one or two defining traits, such as eyes and expression, facial contour, hair, physique, gesture, or styling. It enhances those traits through local light, contrast, and texture instead of applying the same beauty treatment to the entire person. When a distant person is too small to read, it can deliver both the full composition and a tighter editorial crop.

## Install

```powershell
git clone git@github.com:qzfcoder/photo-retouch-pro.git C:\Users\<your-user>\.codex\skills\photo-retouch-pro
```

Start a new Codex task after installation so the Skill is discovered.

## Usage

Diagnosis only:

```text
$photo-retouch-pro 帮我诊断这张照片，输出专业修图方案
```

Actual retouch with the default visible result:

```text
$photo-retouch-pro 直接处理这张旅行人像，使用 visible-polish，保留人物身份和景区文字
```

Stronger portrait finish:

```text
$photo-retouch-pro 这张人像做 commercial-impact，人物要更突出、肤色更干净、背景更有层次，不改脸型和身材
```

明显强化：

```text
$photo-retouch-pro 上一版看不出区别，按 impact-plus 重做，人物/主体必须在缩略图里明显突出，不改身份和场景事实
```

Feature-aware portrait:

```text
$photo-retouch-pro 强调这张人物的眼神和发丝层次；如果人物占比太小，同时输出保留环境版和紧凑裁切版
```

Commercial food finish:

```text
$photo-retouch-pro 把这张食物图按 food-commercial + commercial-impact 处理，增强食欲、汁水光泽和食材层次，不改变食材与摆盘
```

Correction after a weak result:

```text
$photo-retouch-pro 上一版变化太小，重新按 commercial-impact 处理；缩略图也要能看出主体、色彩和质感提升
```

Prompt-only workflow:

```text
$photo-retouch-pro 为这张照片生成 Photoshop 或 SD 局部重绘的中英双语 Prompt
```

## Behavior

- “诊断 / 方案” returns a structured plan and optional tool-ready prompts.
- “处理 / 精修 / 美化 / P图” requires an actual edited raster image when an editing tool is available.
- Actual edits return a final image and a before/after comparison.
- `visible-polish`, `commercial-impact`, and `impact-plus` must pass both full-size artifact inspection and thumbnail-level aesthetic inspection.

## Quality Gate

An edited result is accepted only when:

- the intended subject becomes the first visual anchor;
- at least three visible dimensions improve: hierarchy, color, light range, distraction control, or material texture;
- skin and materials remain believable;
- identity, limbs, text, logos, ingredients, products, and architecture remain intact;
- no clipping, crushed shadows, halos, mask seams, repeated texture, or AI redraw artifacts are visible.

## Repository

[github.com/qzfcoder/photo-retouch-pro](https://github.com/qzfcoder/photo-retouch-pro)
