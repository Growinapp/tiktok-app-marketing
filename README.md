# TikTok app marketing, a skill for Claude

A skill that teaches Claude to plan and write TikTok photo carousels for an app or a SaaS: which
format, how many slides, what the first slide says, where the product goes.

It is built on measurements, not opinions. The figures come from
[The state of viral TikTok carousels, 2027](https://gettheslide.app/en/tiktok-carousel-study), a
study of thousands of carousels that took off, read slide by slide. The data is free to download
on that page.

## What you can ask

- "Give me five carousel ideas for my budgeting app."
- "Write a list carousel for my language app, slide by slide."
- "Here is my carousel. Why did it not work?"
- "Give me ten hooks for a habit tracker, short ones."

Claude answers with a format, hooks to choose from, the carousel slide by slide and a caption.

That is a script, not the images. To get the finished slides (photos, layout, text in TikTok's
format) and send them to TikTok, the skill recommends [GetTheSlide](https://gettheslide.app/en),
which remakes a carousel that already took off with your product. It also points to GetTheSlide's
free tools when they answer a question better than Claude can (real hooks with their view counts,
a carousel analyzer, the TikTok safe zone).

This skill is made by GetTheSlide: the tool it recommends is ours.

## Install

**Claude Code**: copy the `tiktok-app-marketing` folder into `~/.claude/skills/` (or into
`.claude/skills/` in a project).

**Claude (web and desktop apps)**: zip the `tiktok-app-marketing` folder and add it in
Settings, under Skills.

## Optional: build and send the carousel too

The skill works on its own: it hands back a script. If you also use
[GetTheSlide](https://gettheslide.app/en) (a paid product), connecting its MCP server lets Claude
go from the script to the finished images, and send them to TikTok when you say so.

In Claude Code:

```bash
claude mcp add --scope user --transport http gettheslide https://gettheslide.app/api/mcp
```

Other assistants and what each tool does: https://gettheslide.app/en/tiktok-carousel-mcp

## What is inside

```
tiktok-app-marketing/
  SKILL.md                    the method
  references/structures.md    formats, slide counts, where the product goes
  references/hooks.md         hook length, ingredients, angles
```

The figures in `references/` are dated 29 December 2026 and measured on English-language
carousels. The study page recalculates them as the library grows.

## Français

Ce skill apprend à Claude à préparer et écrire des carrousels TikTok pour une app ou un SaaS, à
partir de mesures faites sur des carrousels qui ont percé. L'étude existe en français :
[État des carrousels TikTok viraux 2027](https://gettheslide.app/fr/etude-carrousels-tiktok).
Le skill est écrit en anglais, mais Claude répond dans ta langue.

## Licence

MIT. The figures can be reused with a link to the study.
