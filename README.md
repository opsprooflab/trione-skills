# TRIONE skills: turn slides, SOPs or an idea into a two-page website

**English** · [繁體中文](README.zh-TW.md)

A free skill for Claude, ChatGPT, Gemini and coding agents. Give the AI your slides, lesson, SOP or just an idea. It builds two HTML files: a home page and a content page, with the outline always on top and no scrolling.

㗊品 TRIONE 免費技能包：把簡報、標準作業或一個點子，做成兩頁網站。[看中文說明](README.zh-TW.md)

[![The free TRIONE flip book: 4 parts, 12 chapters](images/book-en.jpg)](https://opsprooflab.github.io/trione/en/)

## Which one do I need?

| Skill | Language | File to download |
|---|---|---|
| [trione-two-page-en](skills/trione-two-page-en/SKILL.md) | English | [trione-two-page-en.zip](https://github.com/opsprooflab/trione-skills/raw/main/downloads/trione-two-page-en.zip) |
| [trione-two-page](skills/trione-two-page/SKILL.md) | Traditional Chinese | [trione-two-page.zip](https://github.com/opsprooflab/trione-skills/raw/main/downloads/trione-two-page.zip) |

## Install

**Claude (web or app, free plan included)**
1. Download the zip above. Do not unzip it.
2. In Settings > Capabilities, turn on code execution and file creation.
3. Go to Customize > Skills, press +, choose to upload a skill, and pick the zip.

**ChatGPT, Gemini or any other AI**
1. Open [SKILL.md](skills/trione-two-page-en/SKILL.md) and copy all of it.
2. Paste it into a new chat, then paste the sentence below.

**Claude Code, Codex, Cursor and other coding agents**
```bash
npx skills add opsprooflab/trione-skills --skill trione-two-page-en
```

## First thing to say

> Follow this skill and turn my idea into a two-page website. I am a beginner. Ask me one question at a time and wait until I say it is done. My idea is: ____

After you approve the outline, building takes about one to four minutes. A long "thinking" message is normal. ChatGPT gives you two files to download. Gemini gives you two blocks of code: save them in one folder with the file names it tells you.

## What you get
- Two pages: `index.html` and `content.html`. They open in any browser.
- The full outline stays on top, and the current cell is lit.
- One screen on a phone upright, a phone sideways and a computer.
- Every cell has its own link, such as `content.html#p2-1`.
- A small "Made with TRIONE" link on each page. **You can remove it**: ask the AI, or delete the line with `class="by-trione"`.

Stuck? The [free flip book](https://opsprooflab.github.io/trione/en/) shows every step, and the skill points you to the right page.

## Privacy
The skill is plain text. It has no scripts, collects nothing and needs no account or key. The credit link only opens our site when someone taps it.

## License
The text of these skills is licensed under [CC BY 4.0](LICENSE). Use it, change it and share it, for work too. When you share the skill or your changed version, keep this credit and say what you changed:

> Based on "TRIONE skills" by [TRIONE (㗊品)](https://opsprooflab.github.io/trione/en/), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

The pages you make with it are yours. You can keep or remove the small link on them.

The book cover image and the TRIONE name are not part of this license.
