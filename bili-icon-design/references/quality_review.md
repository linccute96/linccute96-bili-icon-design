# Quality Review

Use this checklist before returning any generated image result to the user. The goal is to catch obvious visual failures early and regenerate once with a corrected prompt when needed.

## Hard-Fail Checklist

1. Element accuracy
- The visible icon subjects must match the user's selected element set.
- Icon groups default to 6 icons unless the user asked for another count.
- Do not replace selected objects with unrelated objects.

2. Layout accuracy
- Default group layout is two rows and three columns.
- Icons should have similar visual weight and even spacing.
- Each icon should read as an independent subject.

3. Background accuracy
- Background must be pure white `#FFFFFF`.
- Fail if the image uses gray, beige, off-white, gradient, texture, transparent background, scene background, floor plane, or decorative environment.

4. Style accuracy
- The image must match the style selected by the user.
- Fail if the image clearly defaults to a different style, mixes unrelated styles, or loses the chosen style's defining texture/material.

5. Brand accuracy
- Unbranded results must not include 小电视, 大会员, logo-like marks, or brand labels.
- 小电视 and 大会员 results must follow `references/brand_prompts.md`.
- Fail if brand elements float, appear as unrelated stickers, repeat excessively, or ignore object-specific rules.

6. Text and watermark
- Fail if any icon contains readable words, letters, logo text, watermarks, UI labels, screenshots, or interface text.

7. Decoration accuracy
- Dynamic flat decorations such as small stars, lightning, ribbons, or bubbles should appear around the icons.
- Decorations must stay secondary and must not become extra icon subjects.

## Regeneration Rule

If any hard-fail item appears, revise the prompt and regenerate once before showing the result. If the second attempt still fails, tell the user the specific issue and provide the corrected prompt instead of pretending the output passed.
