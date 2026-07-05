---
name: bili-icon-design
description: >-
  Generate Bilibili-style app, website, banner, guide-page, activity, membership,
  gift, campaign, and feature icons or illustration prompts through a required
  four-step flow that offers five concrete element-set options for the user's
  theme, asks for icon style, generates an unbranded version, then optionally
  generates a branded 小电视 or 大会员 version. Use when the user asks for icon
  design, app icons, B-site/Bilibili-style icons, 小电视/大会员 branded icons, 3D
  icons, clay icons, stickers, pixel icons, Chinese-style icons, inflatable
  icons, cyber icons, hand-drawn icons, or wants image generation for a
  UI/app/official-site icon without writing the prompt themselves.
---

# Bili Icon Design

## Core Rule

Do not ask the user to write a prompt or fill a parameter table. Run the required staged conversation: element set first, style second, unbranded image third, optional branded image fourth.

Use this skill for app, official-site, banner, guide-page, activity, product feature, membership, gift, campaign, and category icon/illustration needs. Do not use it for realistic product photography, full UI mockups, game UI screens, or requests that mainly need 4K photorealistic rendering.

## Required Workflow

### 1. Offer Five Element Sets

When the user states a theme such as `综艺类图标`, `会员营销主题图标`, or `暑期活动图标`, do not generate immediately. Reply with exactly five numbered element-set options and wait for the user to choose.

Format:

```text
可以生成[主题]图标，但需要确认具体哪一组元素。比如：
1. [元素1]、[元素2]、[元素3]、[元素4]、[元素5]、[元素6]
2. [元素1]、[元素2]、[元素3]、[元素4]、[元素5]、[元素6]
3. [元素1]、[元素2]、[元素3]、[元素4]、[元素5]、[元素6]
4. [元素1]、[元素2]、[元素3]、[元素4]、[元素5]、[元素6]
5. [元素1]、[元素2]、[元素3]、[元素4]、[元素5]、[元素6]
（也可以告诉我你想要完全不同的画面）
```

Rules:

- Each option must be a coherent visual set, not a parameter card.
- Each option should contain 6 concrete icon objects by default.
- Use the user's theme to infer suitable objects. For `综艺类`, include items such as麦克风、舞台灯、游戏转盘、奖杯、场记板、应援牌、喇叭、摄像机、掌声牌、明星卡.
- Parse short replies like `1`, `A:1`, `选2`, or `第二组` as the chosen element set.
- If the user already provides an exact element list and says to use it directly, treat that list as the selected set and proceed to style selection. If the list has fewer than 6 objects and the user did not clearly ask for an exact-only set, add coherent supplemental objects while writing the prompt so the default output remains 6 icons.

### 2. Ask For Style

After the user chooses the element set, ask for style before generating. Load `references/style_prompts.md` and present the style menu. Do not default to `3D 玩具风格`.

Use this format:

```text
图标风格类型偏向：
- 💎 3D玩具风格（高端3D建模渲染 + 真实精致材质）
- 🌸 日系赛璐璐平涂风格（精细原画手绘 + 优雅压感钢笔线稿）
- 🧸 Q版粘土潮玩风格（超轻手工粘土 + 真实手捏指纹肌理）
- 🕹️ 赛博朋克机能风格（酸性科技机能 + 强体积结构）
- 👾 像素游戏风格（16位复古掌机 + 像素完美对齐）
- ✏️ 马克涂鸦风格（不闭合粗重墨线 + 斑驳蜡笔肌理）
- 🎨 韩系单色风格（极简平面单色块 + 粗糙蜡笔磨砂颗粒）
- 🏮 国风水彩风格（纸本重彩淡彩 + 极细手绘炭笔/墨线）
- 🪁 可爱拙拙风格（孔版/丝网印刷肌理 + 斑驳蜡笔粗轮廓）
- ☁️ 充气膨胀风格（多巴胺高饱和配色 + 边缘热合压边线，气球般紧绷张力）

还有特殊需求吗？（可多选，不选跳过）
- [ ] 需要留出文案空间（图片上方/下方留白）
- [ ] 氛围偏专业严肃
- [ ] 氛围偏温暖活泼
- [ ] 氛围偏科技未来
- [ ] 使用特定品牌主色：____
```

Rules:

- Accept a number, emoji/name, or short description as the style choice.
- Accept optional requirements if the user provides them; otherwise skip them.
- Do not ask about brand elements in this step.

### 3. Generate The Unbranded Image

After style is selected, build a complete Chinese prompt and call image generation if available.

Prompt requirements:

- Include the selected element set, selected style, icon usage scenario, layout, background, color direction, size, and exclusions.
- Write one complete Chinese paragraph, not a keyword pile.
- Keep each icon as an independent subject with consistent size and visual weight.
- A group of icons defaults to 6 icons, displayed as a clean two-row, three-column grid with enough breathing room.
- Background must be pure white (`#FFFFFF`). Do not use off-white, gradients, textures, transparent backgrounds, photo scenes, or decorative environment backgrounds.
- If the selected style does not specify a color palette, use the default palette: high-saturation colors with strong contrast; macaron pink and sky blue as the main classic pink-blue warm/cool contrast; butter yellow and white as secondary accent contrast colors at about 10% of the image, forming a lively Q-style three-color palette with pink and blue. If the selected style has explicit color requirements or color-related exclusions, the style's color requirements take priority.
- Every generated image must include this exact decoration requirement: `动态点缀元素：图标周围都有细小的二维扁平手绘感装饰（如小星星、闪电、彩带、气泡等），元素尺寸大小不一。` These decorations should surround each icon, remain secondary to the icon subjects, and not become unrelated small props.
- Do not include 小电视, 大会员, logo-like marks, text, watermark, UI screenshots, realistic photo backgrounds, complex borders, or unrelated small props.
- Before showing the result or asking about brand elements, run the Quality Review Gate.

After generating, ask exactly:

```text
是否需要加品牌元素？
- 小电视
- 大会员
- 否
```

### 4. Generate The Branded Version Or Finish

After the user chooses a brand option:

- `小电视`: load `references/brand_prompts.md`; apply either 小电视触角 or 小电视剪影 according to each icon's object-specific rules first, then its shape. Coffee/cups must use 小电视剪影 and must not use 小电视触角. Magnifying glasses/放大镜, historical photo/photo-frame icons/历史照片/相框, and globes/地球仪 must use 小电视触角 and must not use 小电视剪影. Headphones, notebooks, and comment/chat bubbles may use 小电视触角 on the top when the shape supports it. Use剪影 for objects that cannot naturally support top antennae and are not in the trigger-specific antenna list. Do not use both on the same icon unless the user explicitly asks.
- `大会员`: load `references/brand_prompts.md`; apply the 大logo placement rules by object category. Each non-glasses icon may contain exactly one pink round brand emblem clasp or integrated pink circular screen/sticker/replacement part with a white `大`, and it must be physically integrated according to the object's structure. For glasses/eyeglasses/reading-glasses icons such as `眼镜` or `阅读眼镜`, strictly allow the icon to include no 大会员 brand element at all; do not force a 大logo onto lenses, frames, bridges, or temples.
- `否`: do not regenerate. Treat the unbranded image from step 3 as final and end.

If the choice is `小电视` or `大会员`, generate a second image using the same element set and style with the selected brand treatment, then end.

## Quality Review Gate

Before returning any generated image result to the user, load `references/quality_review.md` and review the result against the checklist. Use `references/quality_cases.md` and the images in `assets/examples/` as visual examples when judging borderline cases.

Hard-fail checks:

- Element count and chosen subjects match the selected element set; icon groups default to 6 icons.
- Default group layout is two rows and three columns unless the user specified otherwise.
- Background is pure white `#FFFFFF`, not gray, beige, gradient, textured, transparent, or scene-based.
- Style matches the user's selected style.
- No text, logo, watermark, UI screenshot, complex border, or unrelated object appears.
- Unbranded images contain no 小电视, 大会员, or logo-like brand marks.
- Branded images follow `references/brand_prompts.md` and integrate brand elements into the icon structure.
- Dynamic flat decorations are present around icons but remain secondary.

If a hard-fail item is found, fix the prompt and regenerate once before showing the result. If the second attempt still fails, explain the specific issue briefly and provide the corrected prompt.

## Prompt Structure

Use this order inside generated prompts:

`生成 [数量，默认6] 个 [主题/物体] 图标，用于 [场景]。图标主体包括... 采用 [风格名称]：...[风格要求]。构图为两排三列的干净网格... 色彩... 背景必须为纯白色 #FFFFFF... 动态点缀元素：图标周围都有细小的二维扁平手绘感装饰（如小星星、闪电、彩带、气泡等），元素尺寸大小不一。[特殊要求]。[品牌元素规范或无品牌排除]。图标尺寸为 [比例/像素]。画面中不要出现文字、Logo、水印、真实照片背景、复杂边框、杂乱小物件或多余 UI 元素。`

Do not include Midjourney-style command syntax, comma-separated keyword lists, `highly detailed`, `4k`, `ultra HD`, or English-only keyword blocks, except fixed style-specific negative suffixes in `references/style_prompts.md`, which must be preserved when those styles are selected.

## Size Mapping

- One icon: `1:1`, `1024x1024`.
- Two icons: `4:3`, `1365x1024`.
- Three or more icons in one image: `16:9`, `1920x1080`.
- Icon groups default to 6 icons in one image, arranged as two rows and three columns.
- If the user specifies another app store, web, or UI size, follow the user.

## Reference Loading

- Load `references/style_prompts.md` before asking the style question and before writing any image prompt.
- Load `references/brand_prompts.md` only after the user chooses `小电视` or `大会员`.
- Load `references/quality_review.md` before returning any image result.
- Load `references/quality_cases.md` when an output is difficult to judge or when refining the quality checklist.

## Dialog Rules

- Do not repeat information already provided by the user.
- Do not generate before the user chooses both an element set and a style.
- Do not ask the user to write a prompt.
- Do not combine the style question and brand question.
- Do not ask `还有什么要补充`; use the structured option menus above.
- Keep all final prompts in Chinese.

## Example

User: `可以生成会员营销主题图标吗？`

Step 1: offer five element sets, such as 礼盒/抽奖机/优惠券/红包/金币.

Step 2: after the user chooses a set, ask for the style menu.

Step 3: after the user chooses a style, generate an unbranded image and ask whether to add `小电视`, `大会员`, or `否`.

Step 4: generate the branded version if requested, or finish if the user chooses `否`.
