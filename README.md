# Apple Design Skill for Claude Code

A Claude Code skill that generates premium, highly polished frontend interfaces adhering strictly to the **Apple Design Language**. Think product launch pages, feature showcases, and luxury web components — minimalist, typography-driven, and pixel-perfect.

## Features

- **Apple-Grade Typography** — SF Pro / system font stack, massive headlines with tight tracking, perfectly balanced hierarchy
- **Extreme Minimalism** — Monochromatic palette, aggressive whitespace, zero visual clutter
- **Premium Motion** — Silky `ease-in-out` transitions, scroll-linked reveals, physics-grounded interactions
- **Responsive Bento Layouts** — Center-aligned hero sections, asymmetric feature grids, alternating content blocks
- **Apple Copywriting Style** — Confident. Short. Punctuated. Benefit-driven.
- **Modern Visual Details** — Subtle glassmorphism, soft depth shadows, smooth squircle radii

## Installation

### Option 1: Project-Level (recommended for teams)

Clone directly into your project's `.claude/skills/` directory:

```bash
cd your-project
mkdir -p .claude/skills
git clone https://github.com/schhaohao/apple-design.git .claude/skills/
```

### Option 2: User-Level (available across all projects)

Install to your global Claude Code skills directory:

```bash
mkdir -p ~/.claude/skills
git clone https://github.com/schhaohao/apple-design.git ~/.claude/skills/
```

### Manual Installation

1. Download or copy the `SKILL.md` file from this repository
2. Place it in either:
   - **Project-level**: `<your-project>/.claude/skills/apple-design/SKILL.md`
   - **User-level**: `~/.claude/skills/apple-design/SKILL.md`

## Usage

Once installed, simply describe what you want to build in Claude Code. The skill activates automatically when you ask for Apple-style interfaces.

**Example prompts:**

```
Build a product landing page for a new pair of wireless headphones
```

```
Create an Apple-style feature showcase for my AI writing app
```

```
Design a premium pricing page with dark mode
```

## What It Generates

- Single-file HTML pages with embedded CSS and JavaScript
- Fully responsive layouts (mobile-first)
- Dark / light mode support
- Smooth scroll animations and micro-interactions
- Semantic, accessible markup

## Design Philosophy

> "Less, but better."

This skill embodies the intersection of extreme technical precision and liberal arts. Every pixel, shadow, and word must rigorously justify its existence. Elegance comes from what you choose to **remove**, not what you add.

## License

See [LICENSE.txt](LICENSE.txt) for complete terms.
