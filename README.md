# Short-Form Script Writing Skill — Claude & ChatGPT

Two AI skills that write the opening of a short-form video script — the part that decides whether anyone keeps watching.

Built for **Reels, TikTok, and YouTube Shorts**, mainly business and tech topics. Works in **Claude** and **ChatGPT**.

Most AI tools give you a generic intro and invented stats. These skills don't. They check your topic, audience, payoff, and tone first, write from a real template library, and never make up numbers, credentials, or deadlines.

## The Two Skills

### 1. Script Hook Writer — the first line

Writes the hook: the first line, the first 1–3 seconds, the line that stops the scroll.

- Built on a library of **~180 hook templates** (curiosity gap, contrarian, call-out, warning, myth breaker, loss aversion, problem-led, story-led, authority, numbered, urgency, value-driven, and 27 viral opener stems)
- **30 retention techniques** for what to say right after the hook
- **On-camera delivery notes** — framing, movement, eye contact, props, starting mid-action
- **5 tone modes** with a recommendation: Intense & Bold, Calm & Educational, Personal Story, Relatable, Urgent
- Returns **3–5 hooks across different hook types**, a **Best pick**, and a **"what to say next"** retention move
- Strict honesty rules: no invented stats or results, first-person hooks flagged *"use only if this is true for you"*

### 2. Lock-In Zone Writer — the next 1–3 sentences

Writes only the lock-in zone: the sentences right after the hook and before List Point 1. This is where most videos lose people — the hook worked, then the next line repeats it or opens with filler.

- **1–3 sentences, 15–45 words** (about 5–10 seconds spoken)
- Sharpens the hook's promise with stakes, proof, contrast, a named concept, or a visual anchor
- Returns **3 options using 3 different methods**, each with a one-line **"On screen:"** visual cue
- Ends on a clean bridge so List Point 1 can start straight after
- Never repeats the hook, never opens with "In this video…" or "Hey guys"
- Same honesty rules: real proof only, clear placeholders where proof is missing

## How They Work Together

```text
Hook                  Lock-In Zone              List Point 1
(first 1–3 seconds)   (next 1–3 sentences)      (your first point)
Script Hook Writer →  Lock-In Zone Writer  →    your script continues
```

1. **Hook** — stop the scroll and make the viewer need the next sentence.
2. **Lock-in** — sharpen the promise and lock the viewer in before the list starts.
3. **List** — deliver the points the hook promised.

Use either skill on its own, or run both in sequence for a complete opening.

## How to Use

### Claude

Each skill is a folder with a `SKILL.md` and reference files.

- **Claude.ai (web/desktop):** download this repository (Code → Download ZIP), then upload the skill folder under **Settings → Capabilities → Skills** if your plan supports custom skills. Toggle the skill on and ask naturally.
- **Claude Code:** place the `script-hook-writer/` and/or `lock-in-zone/` folder in your Claude Code skills directory.

### ChatGPT

ChatGPT doesn't load skill folders the same way, so give it the files directly:

1. Start a new chat (or create a Custom GPT / Project if you have access).
2. Upload or paste the contents of the skill's `SKILL.md` **and** its files in `references/`.
3. Tell it: *"Follow these instructions exactly for my short-form scripts."*
4. Ask for your hook or lock-in zone as below.

For the full workflow, upload both skills' files in the same chat.

### Example prompts

```text
Give me hooks for a reel about how AI saves small businesses time.
```

```text
How should I start this video about automating client emails?
```

```text
Here's my hook: "Stop wasting money on ads that don't work."
Point 1 is about fixing the offer before the ad. Write the lock-in zone.
```

```text
Write the hook and the lock-in zone for a Short about
why most creators quit before 100 videos.
```

The hook skill will confirm your tone (with a recommendation) before writing. The lock-in skill needs your exact hook and what Point 1 is about.

## Repository Structure

```text
short-form-script-writing-skill-claude-chatgpt/
├── README.md
├── script-hook-writer/
│   ├── SKILL.md
│   └── references/
│       ├── my-hooks.md              # ~180 hook templates
│       ├── retention-techniques.md  # 30 retention techniques
│       └── on-camera-delivery.md    # first 1–3 seconds on camera
└── lock-in-zone/
    ├── SKILL.md
    └── references/
        └── lock-in-zone.md          # rules, methods, and examples
```

## Honest Notes

- These skills write **openings** — hooks and lock-in zones. They don't write your full script, list points, rehooks, or CTAs.
- They will ask for real details instead of inventing them. If a hook needs a number you don't have, you'll get a marked placeholder, not a fake stat.
- Output quality depends on what you give them: a clear topic, a specific viewer, and a real payoff produce much stronger hooks.
- There is no packaged `.skill` download or Release yet — use the folders in this repo as described above.

## Who This Is For

Creators, founders, and marketers making short-form business/tech content who want scroll-stopping openings without generic AI intros or made-up numbers — in whichever AI tool they already use, Claude or ChatGPT.
