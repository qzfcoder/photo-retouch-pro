# photo-retouch-pro

A Codex Skill for professional photo retouching direction, producing controlled local-edit plans and AI retouch prompts while preserving identity, composition, and natural texture.

`photo-retouch-pro` 是一个专业照片精修导演 Skill。它不会默认进行夸张 AI 重绘，而是先诊断照片问题，再输出克制、可控、适合局部修图的执行方案和提示词。

## 适用场景

- 人像自拍：祛痘、控油、轻微黑眼圈、肤色不均、保持五官和脸型不变。
- 商业写真：肤质细化、光影统一、背景轻微清理、整体质感提升。
- 健身照片：校正肤色偏色、增强肌肉原生光影、保留身体比例和姿势。
- 风光照片：通透度提升、白平衡校正、杂物清除、层次优化。
- 食物静物：提升食材质感、校正餐桌偏色、增强色彩层次、保留真实摆盘。
- 基础修复：水印、污渍、灰尘、路人、轻微模糊、倾斜校正。

## 安装方式

把仓库克隆到 Codex 的 skills 目录：

```bash
git clone git@github.com:qzfcoder/photo-retouch-pro.git ~/.codex/skills/photo-retouch-pro
```

Windows 示例：

```powershell
git clone git@github.com:qzfcoder/photo-retouch-pro.git C:\Users\<your-user>\.codex\skills\photo-retouch-pro
```

安装后，新开一个 Codex task，使用 `$photo-retouch-pro` 触发。

## 使用方式

基础调用：

```text
$photo-retouch-pro 帮我诊断这张照片，输出修图方案
```

只输出提示词：

```text
$photo-retouch-pro 给这张图生成适合 PS 生成填充和 SD 局部重绘的中英双语 prompt
```

带限制条件：

```text
$photo-retouch-pro 精修这张自拍，只祛除痘印和油光，不改脸型、不改五官、不换背景
```

纠错重制：

```text
$photo-retouch-pro 上一轮修图把手臂画变形了，请重新输出保留身体结构的修图方案
```

## 输出内容

Skill 会按固定结构输出：

1. 图像诊断报告
2. 选定修图模式
3. 分区操作细则
4. 全局锁定清单
5. 中英双语正向 Prompt
6. 固定负面 Prompt
7. 风险预警与规避

## 示例 1：健身房自拍

输入：

```text
$photo-retouch-pro 这张健身房自拍帮我处理一下，保留手臂形状和身体比例
```

预期方向：

- 选定模式：`portrait-commercial-retouch`
- 优化手臂偏橙肤色、衣物暗部、镜面反光和整体清晰度。
- 锁定自拍姿势、手机遮脸状态、手臂肌肉结构、黑色穿搭和健身房构图。
- 禁止液化增肌、瘦身、改手臂形状、重绘背景。

示例正向 Prompt：

```text
局部精细化健身人像修图，保持原图构图、透视、自拍姿势、身体比例、手臂肌肉结构和健身房环境不变，仅针对手臂肤色偏橙、衣物暗部、镜面反光和背景轻微杂乱进行克制优化，统一自然肤色，保留真实皮肤质感和原生肌肉光影，轻微提升清晰度与画面通透度，无畸变，无液化，无过度重绘。
```

## 示例 2：食物静物照

输入：

```text
$photo-retouch-pro 这张食物照片处理一下，让它更干净更有食欲，不改变菜品和摆盘
```

预期方向：

- 选定模式：`scenery-retouch`
- 轻微校正木桌偏暖色，增强沙拉、鱼肉、蔬菜和酱汁的色彩层次。
- 收住餐具和饮品高光，轻微提高清晰度。
- 保留菜品结构、餐盘位置、饮品、餐桌环境和原始构图。

示例正向 Prompt：

```text
局部精细化食物静物修图，保持原图构图、餐盘位置、食材结构、饮品和餐桌环境不变，仅针对食材色彩层次、酱汁光泽、餐具高光和木桌偏暖色进行克制优化，提升食物新鲜感和画面通透度，保留真实摆盘与自然质感，无重绘，无新增食材，无构图裁切。
```

## 固定负面 Prompt

```text
面部塑料感，五官扭曲，眼嘴歪斜，过度磨皮丢失皮肤纹理，肢体畸形扭曲，背景错乱，文字变形，整张图全局重绘，夸张瘦脸，网红整容脸，画面模糊失真，马赛克噪点，身份变化，年龄变化，服装款式变化，构图裁切变化。
```

## 设计原则

- 优先局部蒙版修图，不做整图重绘。
- 优先保留原图身份、构图、比例、文字和场景事实。
- 人像默认不改脸型、五官、发型和身体结构。
- 食物默认不新增食材、不改变摆盘、不制造虚假质感。
- 风光默认不替换天空、不改变建筑和地形结构。
