---
name: photo-split-editorial-poster
description: "Create one premium 3:4 split editorial poster per uploaded photo, preserving the photo above and illustrating it minimally below. Use for photo-to-poster requests, not collages."
---

# Photo Split Editorial Poster

为每一张用户上传的照片制作一张独立成品：上半为保真的摄影画面，下半为留白充足的纸感极简手绘封面插画。适用于摄影海报、艺术出版物封面、儿童绘本气质的照片再创作；不适用于拼贴、多图合成或需要改变主体身份/故事的图像编辑。

## 核心约束

- 一张源照片对应一张单独输出。用户上传多张照片时，逐张生成并分别交付；绝不把不同照片放进同一张拼贴、网格或拼版中。
- 成品严格为竖版 3:4（建议 1500 × 2000 px）。以画面中线精确分为上下两半，各占成品高度的 50%。
- 上半必须能明确识别为原照片：保留主体、构图关系、真实材质、自然光影及原始色彩氛围。只允许克制的高端摄影调色，使其接近杂志摄影或艺术出版物素材。
- 为适配 3:4 与 1:1 上半区域，只能自然延展天空、地面或环境背景；不得拉伸、变形、重绘或替换主主体，不得改变人物身份、姿势、物体结构或关键叙事关系。
- 下半不是照片的再绘制。提取最可辨识的主体、轮廓、姿态和关系，压缩为小而居中的纸感手绘封面插画；主体约占下半区域的 10%–20%，其余保留大面积粗糙白纸或浅色纸留白。
- 下半以略微不稳定但精致的手绘线条表达结构，以少量完整、克制的丙烯平涂色块建立主体。仅从上半照片取色并压缩至不超过 4 个主色；保留纸纹、手工笔触与轻微不规则边缘。
- 可选少量简短文字（标题、地点、年份、数字或短句）。只有在可从照片或用户文字可靠判断时才使用；不确定时宁可不加。文字要稀疏、安静地融入留白，避免品牌、促销或模板化语气。

## 生成流程

1. 先逐张观察照片，确定不可改变的主体与关系、可自然延展的背景，以及下半最少但足以识别主题的形状与色块。不要臆造照片中不存在的元素。
2. 对每张照片单独调用图像生成/编辑工具。若有本地文件路径，使用 `referenced_image_paths`；若照片仅存在于对话中，使用只覆盖目标照片的最小 `num_last_images_to_include`。多张上传时，明确提示工具当前仅处理哪一张，完成后再处理下一张。
3. 将以下要求融合到该张照片的编辑提示中，并补充该照片实际可见的主体与环境描述：

   > Create exactly one premium vertical 3:4 editorial poster from this single reference photo. Divide the final canvas into two equal-height 50/50 halves. Upper half: retain this exact photo's main subject, composition, realistic texture, natural lighting, shadows, and color atmosphere; apply only subtle refined magazine color grading. Extend only unobtrusive sky, ground, or environmental background as needed; never stretch, distort, replace, or alter the main subject. Lower half: on rough warm-white or light paper, create a highly reduced hand-drawn cover illustration of the same identifiable subject, silhouette, pose, and narrative relationship. Keep it small and centered, occupying only 10–20% of the lower half, with generous blank paper space. Use delicate slightly unstable ink-like hand lines plus a few restrained complete acrylic flat color blocks. Extract the palette from the upper photo and use no more than four main colors. Preserve paper grain, hand-applied brush texture, and lightly irregular edges. Optional tiny sparse text only if supplied or reliably visible. Quiet, poetic, childlike yet sophisticated independent art-book cover. No collage, no extra photos, no commercial cartoon, e-commerce styling, template look, colored pencil, crayon, watercolor bleed, pure line art, detailed realism, heavy oil paint, smooth digital illustration, or 3D texture.

4. 生成后检查：画布是否为 3:4、分界线是否在正中、上半是否仍保真、下半是否小主体大留白、是否只有一张源照片、色块是否不超过四种主色。任一条件不满足时，针对该问题重新生成该张，不影响其他照片。

## 交付

按原始照片顺序分别输出每一张最终海报，并用简短编号或源照片描述区分。不要另附多图拼贴预览来代替单张成品。
