# AI skills

Skills for [Claude Code](https://claude.com/claude-code).

| Skill | What it does |
|---|---|
| [recruiter-email](recruiter-email/SKILL.md) | Drafts and checks messages to recruiters, phrase by phrase, against professional writing standards |
| [natural-phrasing](natural-phrasing/SKILL.md) | Checks each phrase so writing sounds the way a fluent person would say it |
| [job-offer-negotiation](job-offer-negotiation/SKILL.md) | Friendly, truthful wording for salary questions, offers and counteroffers |

## Install

```bash
git clone https://github.com/ryantthomas/ai-skills.git
mkdir -p ~/.claude/skills
ln -s "$PWD/ai-skills/recruiter-email" ~/.claude/skills/recruiter-email
ln -s "$PWD/ai-skills/natural-phrasing" ~/.claude/skills/natural-phrasing
ln -s "$PWD/ai-skills/job-offer-negotiation" ~/.claude/skills/job-offer-negotiation
```
