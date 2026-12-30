# Short-Form Script Writing Skill — Claude & ChatGPT

Four AI skills that write a short-form video script section by section — hook, lock-in zone, list points, and the mid-video rehook. The parts that decide whether anyone keeps watching.

Built for **Reels, TikTok, and YouTube Shorts**, mainly business and tech topics. Works in **Claude** and **ChatGPT**.

Most AI tools give you a generic intro and invented stats. These skills don't. They check your topic, audience, payoff, and tone first, write from a real template library, and never make up numbers, credentials, or deadlines. Each skill writes **only its own section** — so you stay in control of the script, piece by piece.

## The Four Skills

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

### 3. List Points Writer — the body of the video

Writes only the list points, from your topic and your lock-in zone word for word. Every point must pay into what the lock-in promised.

- **4 points by default** (2–4 if material is thin, 5–6 only if each adds something new)
- Each point: **25–60 words, 2–4 short sentences**, one job per point
- **8 proven styles** — scene + concrete scale, familiar comparison, concept → mechanic → future, numbered claim + proof, story beat, contrast, demo-first checklist, differentiator + benefit stack
- Every claim anchored in a concrete number, comparison, brand, or person — never invented
- One-line **"On screen:"** visual cue under each point

### 4. Rehook Writer — the mid-video retention line

Writes only the rehook: the line between list points (after Point 2, or Point 1 in a short video) that opens a new curiosity loop so viewers don't swipe away halfway.

- **8–25 words, 1–2 sentences**, placed 25–50% into the video
- Returns **3 options using different methods** — escalation, twist/pivot, mechanism twist, theme callback, zoom-out, stack, framework pivot, objection handler — plus a recommendation
- Each option gets an **"On screen:"** pattern-interrupt cue (punch-in, title flash, new B-roll)
- Never opens with "Also", "Next up", or "Moving on to my next point"
- Same honesty rules: placeholders instead of invented numbers or results

## How They Work Together

```text
Hook              Lock-In Zone          List Points            Rehook
(first 1–3 sec)   (next 1–3 sentences)  (the body)             (after Point 1–2)
Script Hook    →  Lock-In Zone       →  List Points         →  Rehook Writer
Writer            Writer                Writer                 (then remaining points)
```

1. **Hook** — stop the scroll and make the viewer need the next sentence.
2. **Lock-in** — sharpen the promise and lock the viewer in before the list starts.
3. **List points** — deliver the points the hook and lock-in promised.
4. **Rehook** — reopen curiosity mid-video so viewers stay for the rest.

Use any skill on its own, or run all four in sequence for a near-complete script. (Closings and CTAs are not covered yet.)

## How to Use

### Claude

Each skill is a folder with a `SKILL.md` and reference files.

- **Claude.ai (web/desktop):** download this repository (Code → Download ZIP), then upload the skill folder under **Settings → Capabilities → Skills** if your plan supports custom skills. Toggle the skill on and ask naturally.
- **Claude Code:** place the skill folders (`script-hook-writer/`, `lock-in-zone/`, `list-points-writer/`, `rehook-writer/`) in your Claude Code skills directory.

### ChatGPT

ChatGPT doesn't load skill folders the same way, so give it the files directly:

1. Start a new chat (or create a Custom GPT / Project if you have access).
2. Upload or paste the contents of the skill's `SKILL.md` **and** its files in `references/`.
3. Tell it: *"Follow these instructions exactly for my short-form scripts."*
4. Ask for your hook, lock-in zone, list points, or rehook as below.

For the full workflow, upload all four skills' files in the same chat.

### Example prompts

```text
Give me hooks for a reel about how AI saves small businesses time.
```

```text
Here's my hook: "Stop wasting money on ads that don't work."
Point 1 is about fixing the offer before the ad. Write the lock-in zone.
```

```text
Topic: why creators quit before 100 videos.
Lock-in zone: [paste your lock-in word for word]
Write the list points.
```

```text
Here are my lock-in and list points: [paste them]
Write a rehook after Point 2.
```

The hook skill will confirm your tone (with a recommendation) before writing. The lock-in skill needs your exact hook and what Point 1 is about. The list points skill needs your topic and lock-in zone word for word. The rehook skill needs what comes before and after it.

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
├── lock-in-zone/
│   ├── SKILL.md
│   └── references/
│       └── lock-in-zone.md          # rules, methods, and examples
├── list-points-writer/
│   ├── SKILL.md
│   └── references/
│       └── list-points.md           # 8 point styles, rules, and examples
└── rehook-writer/
    ├── SKILL.md
    └── references/
        └── rehooks.md               # rehook methods and examples
```

## Honest Notes

- These skills write the **hook, lock-in zone, list points, and rehook**. They don't write closings or CTAs yet.
- They will ask for real details instead of inventing them. If a line needs a number you don't have, you'll get a marked placeholder, not a fake stat.
- Output quality depends on what you give them: a clear topic, a specific viewer, and a real payoff produce much stronger scripts.
- There is no packaged `.skill` download or Release yet — use the folders in this repo as described above.

## Who This Is For

Creators, founders, and marketers making short-form business/tech content who want scroll-stopping scripts without generic AI intros or made-up numbers — in whichever AI tool they already use, Claude or ChatGPT.
