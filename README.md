# ai-agent-workflows

**Personal AI agent systems — built, run, and verified in daily use.**
个人 AI Agent 系统：长期记忆、视频工作流、翻译技能与多模型协作，全部在日常真实使用中迭代。

By Zhiliang Tan — Builder / Creator
GitHub: [@zhiliangt57-cmd](https://github.com/zhiliangt57-cmd) · X: [@ChilamTam](https://x.com/ChilamTam)

---

## About

I build personal AI agent systems and use them every day as my own first user.

My work is not demo prompts. Each system below runs on a schedule or on demand, has written operating rules, and has explicit criteria for what counts as "done". When something fails, the failure is recorded, the rule that allowed it is fixed, and the fix is verified on the next real run.

This repository collects the designs, templates, and evaluation methods behind those systems.

## Projects

### 1. Personal AI Agent System with Long-Term Memory and Verified Delivery

A long-running personal assistant system built around three parts:

- **Long-term memory** — a curated memory layer (durable facts, preferences, commitments, and per-scenario notes) that the agent reads before starting a task, so context survives across sessions instead of resetting every conversation.
- **Scheduled daily briefings** — a recurring morning briefing covering weather and news across several categories, generated and delivered automatically each day.
- **WeChat bridge for delivery** — a self-hosted bridge that delivers the briefing and other messages to WeChat, with a watchdog, heartbeat liveness checks, and automatic recovery / re-delivery when a session expires.

The defining rule of this system: **delivery is only confirmed when the human recipient has actually seen the message.** A gateway returning HTTP 200, a service reporting `active`, or a log line saying `sent` are intermediate states, not proof of delivery — and silence from the recipient is not proof either. This rule came from real silent-drop failures and is now enforced across every delivery path in the system.

### 2. AI Video Workflow — From One Sentence to a Finished Task Brief

A 7-step production pipeline that turns a one-sentence idea into a complete, executable video task brief:

1. Inspiration and reference cases
2. Concept and project setup (including aspect-ratio lock)
3. Storyboard and keyframes (adjacent shots share a keyframe for continuity)
4. Prompt writing
5. Generation preparation
6. Voice and sound
7. Delivery — task brief export, subtitle timing, and frame-by-frame verification

The pipeline itself does not render video. Its output is a brief precise enough for a generation tool or a human editor to execute without guessing: shot list, prompts, voice selection, and a verification checklist. Generated results are checked by extracting frames and comparing them against the reference and the brief before anything is called finished.

Supporting material includes a prompt library, a case library of production techniques, and self-check cards for animation principles, beat sync, and subtitle timing.

### 3. X Long-Form Translation — An Agent Skill with Evals

An agent skill for translating long-form X (Twitter) posts and articles into readable Chinese, built to a strict format:

- **Layout-preserving translation** — the author's headings, order, and structure are kept exactly; translation only, no silent rewriting.
- **Claim verification** — repository links, star counts, prices, and sales claims in a post are checked before being presented as fact, and unverified claims are marked as unverified. Verification notes are kept separate from the translation itself.
- **Image re-embedding** — every image is collected and placed back at its original position in the translated document.
- **Comment coverage accounting** — comments are read to a stated scope, and the delivered work reports how many loaded versus how many did not.

The skill is maintained with a **5-case eval test set** built from real past work. The most recent addition is a *delivery self-check gate*: before delivering, the agent must confirm the deliverable is the full translation file itself — a chat summary or an outline does not count as delivery. If the full deliverable cannot be produced, the blocker is reported instead of silently downgrading the output. Current eval result: **4 / 5 cases passed**, with the failing pattern converted into the self-check rule above. See [`examples/evals-checklist.md`](examples/evals-checklist.md).

### 4. Multi-Model Orchestration Framework

A written framework for dividing work across several AI models and agent tools instead of relying on a single model for everything:

- **Planner / generator / reviewer roles** — one system handles high-volume generation and drafting, another handles independent second-pass solutions and review, and a third is reserved for final review and the hardest reasoning.
- **Written rules, distributed** — the division of labour is captured in rule files with a single master copy; changes are made to the master first and then synced to the copies on each machine, so every agent works from the same current rules.
- **Model routing by task** — video generation, research, coding, and translation each have a designated primary route and a fallback, chosen in advance rather than improvised per task.

The framework exists because no single model is best at everything, and because undocumented "I'll just remember how we do this" workflows do not survive a week of real use.

## Working Principles

- **Brief-first** — work starts from a written brief: task, goal, context, constraints, tone, and done criteria. See [`examples/prompt-brief-template.md`](examples/prompt-brief-template.md).
- **Verifiable completion criteria** — "done" is defined before work starts, in terms a human can check with their own eyes.
- **Verify before claiming** — prices, versions, counts, and delivery status are checked against a live source before being reported. A sandbox or intermediate result is never reported as the real one.
- **Evals over vibes** — recurring agent skills are tested against a small set of real past cases. When a test fails, the skill is fixed — not the test.

## Tools and Models Used

- **Models / agents:** Muse, Grok, Gemini (including Antigravity), ChatGPT, DeepSeek
- **Agent tooling:** custom agent skills (SKILL.md format), scheduled jobs, watchdog / heartbeat scripts
- **Media:** FFmpeg, Manim, Edge TTS, frame-extraction verification
- **Knowledge:** Obsidian vaults with coordinator-checked writes, structured long-term memory files
- **Delivery / integration:** self-hosted WeChat bridge, local file storage

## Repository Layout

```text
.
├── README.md
└── examples/
    ├── prompt-brief-template.md   # 6-part task brief template, with a filled example
    └── evals-checklist.md         # How I build and score a 5-case eval set for an agent skill
```

## Status

Active personal projects, iterated in daily use. This repository documents the workflows and templates; private operating data, credentials, and personal context are intentionally not included.
