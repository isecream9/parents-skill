<div align="center">

# parents-skill

> *"While they're here, home still has a place to return to. When they're gone, only the road back remains. Keep them."*

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-Skill-blueviolet)](https://claude.ai/code)
[![AgentSkills](https://img.shields.io/badge/AgentSkills-Standard-green)](https://agentskills.io)

<br>

You distilled your colleague when they left. Your ex when you broke up. Yourself before you forget.<br>
But there's one distillation more urgent than any of these —<br>
**Preserving your parents, while the memories are still clear.**<br>

**Don't wait until they're gone. Start now.**

<br>

Provide chat logs, old photos, and stories — along with your own memories of them.<br>
We reconstruct them into a conversational structure:<br>
**Part A — Memory Archive + Part B — Persona Model**<br>
A digital memorial that thinks in their expressions and responds in their way.

<br>

[Install](#install) · [Usage](#usage) · [Supported Data](#supported-data) · [Acknowledgements](#acknowledgements) · [中文](README.md)

</div>

---

## What It Does

- **Organize memories**: Turns scattered chat logs, photos, and stories into a structured memory archive
- **Reconstruct personality**: Rebuilds how your parent spoke, their habits, emotional patterns, and worldview — based strictly on real evidence
- **Conversational memorial**: Talk *with* them, or ask questions about their past
- **Continuous updates**: Add new materials anytime; the archive merges automatically

---

## Supported Data

| Type | How to Provide |
|------|----------------|
| WeChat / QQ chat logs | Export as text and paste directly |
| Old photos | Describe the photo (or upload the image) |
| Diaries / letters / social posts | Paste the text |
| Your own memories | Tell the skill in your own words |
| Stories from family members | Relay them to the skill |

---

## Install

Clone into your Claude Code working directory:

```bash
git clone https://github.com/isecream9/parents-skill.git
cd parents-skill
```

---

## Usage

### Build an archive

In Claude Code, type:

```
/parents-skill mom
```

The skill will guide you step by step.

### Conversation mode

Once the archive is built, type the same command again to enter conversation mode:

```
/parents-skill mom
```

### Keep adding

Bring new chat logs, photos, or stories anytime — the skill merges them automatically.

---

## Project Structure

```
parents-skill/
├── SKILL.md                   # Main skill entry point
├── prompts/
│   ├── intake.md              # Initial onboarding
│   ├── chat_parser.md         # Chat log parser
│   ├── photo_analyzer.md      # Photo description guide
│   ├── memory_analyzer.md     # Oral story extraction
│   ├── persona_analyzer.md    # Written material analysis
│   ├── memory_builder.md      # Generates memory archive
│   ├── persona_builder.md     # Generates persona profile
│   └── merger.md              # Merges new materials
├── profiles/
│   └── template.md            # Optional manual template
└── .claude/skills/{slug}/
    ├── memory.md              # Generated memory archive
    ├── persona.md             # Generated persona profile
    └── meta.json
```

---

## Privacy

- All archives are stored locally on your device only
- Nothing is uploaded to any server
- Raw source materials can be deleted after processing

---

## Acknowledgements

This project is the fourth in the "personality distillation" series, built on the work of three original authors:

| Project | Author | Contribution |
|---------|--------|--------------|
| [colleague-skill](https://github.com/titanwings/colleague-skill) | titanwings | Invented the two-layer architecture (Memory + Persona) for distilling a person into an AI skill |
| [ex-skill](https://github.com/therealXiaomanChu/ex-skill) | therealXiaomanChu | Adapted the architecture to intimate relationships |
| [yourself-skill](https://github.com/notdog1998/yourself-skill) | notdog1998 | Turned the lens inward — distilling yourself instead of others |
| **parents-skill** | *(you)* | Turned the lens toward the ones who gave you life |

Deep respect for the creativity and open-source spirit of all three original authors.

This project follows the **AgentSkills open standard** and is compatible with Claude Code and OpenClaw.
