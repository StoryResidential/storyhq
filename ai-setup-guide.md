# Story AI Setup Guide

How to point every AI Story uses at the rules in this repository, and what to do when the rules change.

---

## How It Works

- All of Story's brand rules are kept in one place online, a shared folder on a website called GitHub.
- Each AI (Claude, ChatGPT, Gemini and Muse) is set up one time to go to that folder and read the brand rules before it does any Story work.
- The rules teach each AI how Story writes, designs, AI-stages photos and works. That way, everything anyone creates looks and sounds like Story, no matter who made it.
- When a Story rule changes, it only gets changed in that one folder on GitHub. Every AI reads the newest version automatically, so they all stay in sync and up to date.
- That's it. Nobody has to resend or re-teach anything. Claude, ChatGPT and Gemini always read the latest rules on their own. Muse is the one exception (see below).

---

## Claude

- **Setup:** paste the text below into Claude's personal preferences in Settings. On a shared Story account, a Project works too: paste it into the Project's instructions.
- Web search must be on, so it can open the links.
- If you already use the story-brand skill from this repository's `skills/story-brand` folder, that does the same job. Turn off the older story-residential-design and story-residential-writing skills. They point to old pages.
- **When rules change:** nothing to do. Start a new conversation and Claude reads the current files.

```
For any Story Residential work, read the current rules from GitHub first. Never work from memory or older copies kept anywhere else.

Always read: https://raw.githubusercontent.com/StoryResidential/storyhq/main/brand-guide.md
For writing: https://raw.githubusercontent.com/StoryResidential/storyhq/main/writing-guide.md
For design: https://raw.githubusercontent.com/StoryResidential/storyhq/main/design-guide.md
For AI staging: https://raw.githubusercontent.com/StoryResidential/storyhq/main/ai-staging-guide.md

If a file can't be opened, say so and stop.
```

---

## ChatGPT

- **Setup:** paste the text below into Settings › Personalization › Custom Instructions. On a shared Story account, a Project or Custom GPT works too: paste it into its instructions.
- Web browsing must be on, so it can open the links.
- **When rules change:** nothing to do.

```
For any Story Residential work, read the current rules from GitHub first. Never work from memory or older copies kept anywhere else.

Always read: https://raw.githubusercontent.com/StoryResidential/storyhq/main/brand-guide.md
For writing: https://raw.githubusercontent.com/StoryResidential/storyhq/main/writing-guide.md
For design: https://raw.githubusercontent.com/StoryResidential/storyhq/main/design-guide.md
For AI staging: https://raw.githubusercontent.com/StoryResidential/storyhq/main/ai-staging-guide.md

If a file can't be opened, say so and stop.
```

---

## Gemini

- **Setup:** open the Gemini app or gemini.google.com and go to Settings › Personal Intelligence › Instructions for Gemini. Press Add, paste the text below, then press Submit. On a shared Story account, a Gem works too: paste it into the Gem's instructions. A Gem is a saved version of Gemini that keeps its own instructions.
- Gemini has to be able to open the links. To check, start a new chat and ask it what Story's brand colors are. If it can't open the links, it will say so.
- This only covers the Gemini app and website. The Gemini built into Gmail and Google Docs keeps its own separate instructions.
- **When rules change:** nothing to do. Start a new chat and Gemini reads the current files.

```
For any Story Residential work, read the current rules from GitHub first. Never work from memory or older copies kept anywhere else.

Always read: https://raw.githubusercontent.com/StoryResidential/storyhq/main/brand-guide.md
For writing: https://raw.githubusercontent.com/StoryResidential/storyhq/main/writing-guide.md
For design: https://raw.githubusercontent.com/StoryResidential/storyhq/main/design-guide.md
For AI staging: https://raw.githubusercontent.com/StoryResidential/storyhq/main/ai-staging-guide.md

If a file can't be opened, say so and stop.
```

---

## Muse

- Muse doesn't keep instructions between chats, so paste this at the start of each Story chat.
- **When rules change:** nothing to update. The link always shows the current rules.

```
Before helping with Story Residential work, open and follow these rules: https://raw.githubusercontent.com/StoryResidential/storyhq/main/brand-guide.md
For writing, also follow: https://raw.githubusercontent.com/StoryResidential/storyhq/main/writing-guide.md
For design, also follow: https://raw.githubusercontent.com/StoryResidential/storyhq/main/design-guide.md
For AI staging, also follow: https://raw.githubusercontent.com/StoryResidential/storyhq/main/ai-staging-guide.md
If you can't open a link, say so and stop.
```

---

## Adding A New Guide

If a new guide file is added to this repository, three places need its link:

- brand-guide.md (The Other Guides line at the top)
- the story-brand skill in `skills/story-brand`
- the Claude, ChatGPT, Gemini and Muse text on this page


## Task-Specific Skills

Claude, ChatGPT, Gemini and Muse find task-specific skills through the live Brand Guide linked in the setup prompts above. For sold-property Instagram Feed briefs, open the [Instagram Property Briefs skill](https://raw.githubusercontent.com/StoryResidential/storyhq/main/skills/story-instagram-property-briefs/SKILL.md). Open it only for that task, and ask for the parent folder if it was not supplied. Reading the link does not install a skill or grant access to a folder.
