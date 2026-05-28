# Shorts Planner

`Shorts Planner` is a Codex skill for planning hook-first short-form videos from rough ideas.

Use it for:

- YouTube Shorts, TikToks, Reels, and short ads
- scene-by-scene video planning
- hooks, payoffs, CTAs, and retention logic
- caption planning
- organic videos, ads, demos, and educational shorts

The skill is intentionally tool-neutral. It plans the video structure and scenes; it does not assume Grok, Kling, Runway, CapCut, real footage, or any other production tool.

## Install

This README is source-repo documentation. Do not include it in the installed skill payload unless you want repository docs copied too.

Install payload:

```text
SKILL.md
agents/openai.yaml
references/
```

Copy the payload to:

```text
~/.codex/skills/shorts-planner/
```

## Usage

```text
use $shorts-planner to plan a 20s cat short about a cat trying to steal food, captions yes
use $shorts-planner to plan a 30s ad for this pet toy, target cat owners, CTA required
use $shorts-planner to make this video idea more hooky and scene-by-scene
use $shorts-planner to create captions for this short
```

## Output

The skill normally returns:

- video strategy
- timestamped scene plan
- visual action and camera/framing notes
- caption text when required
- audio/sound notes
- retention reason per scene
- ending, CTA, and loopability notes
- quality check
