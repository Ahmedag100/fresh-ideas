# fresh-ideas

An agent skill: when the user asks for ideas, generate genuinely new ones — never recycle their past requests or projects back to them as if they were new.

## Install
Copy `SKILL.md` into your agent's skills folder (e.g. `~/.muse/skills/fresh-ideas/SKILL.md` or your custom-skills directory).

## The rule
Before suggesting anything, check what the user already asked for or built, exclude it, and think from scratch. Recommend one idea honestly, say why, and let the user choose. Building on a previous idea is fine only when the user asks for that explicitly.
