# Bili Icon Design Skill

`bili-icon-design` is a Codex skill for generating Bilibili-style icon prompts and images. It guides users through element selection, style selection, unbranded generation, optional brand integration, and quality review.

## What It Does

- Offers five concrete element-set options for a requested icon theme.
- Asks users to choose an icon style instead of defaulting to one style.
- Generates an unbranded version first.
- Optionally generates a branded version with 小电视 or 大会员 elements.
- Runs a quality review gate before returning results.
- Includes correct and incorrect visual examples for review guidance.

## Install

### Option 1: Install With Codex Skill Installer

Ask Codex:

```text
Use $skill-installer to install https://github.com/linccute96/bili-icon-design/tree/main/bili-icon-design
```

Restart Codex after installation.

### Option 2: Manual Install

Copy the `bili-icon-design` folder into your Codex skills directory:

```text
~/.codex/skills/bili-icon-design
```

Restart Codex after copying.

## Usage

Invoke the skill in Codex:

```text
$bili-icon-design 帮我生成一组综艺类图标
```

The skill will ask you to choose:

1. A concrete element set.
2. A visual style.
3. Whether to add brand elements after the first unbranded image.

## Repository Structure

```text
bili-icon-design/
├── SKILL.md
├── agents/
│   └── openai.yaml
├── references/
│   ├── style_prompts.md
│   ├── brand_prompts.md
│   ├── quality_review.md
│   └── quality_cases.md
└── assets/
    └── examples/
        ├── correct/
        └── incorrect/
```

## Notes

The visual examples under `assets/examples/` are review references. In Codex environments with image-viewing support, they can be used for visual comparison. In text-only environments, the skill falls back to the written rules in `references/quality_review.md` and `references/quality_cases.md`.
