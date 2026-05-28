---
name: shorts-planner
description: Plan high-retention short-form videos, ads, product demos, educational shorts, reels, TikToks, and YouTube Shorts from rough user inputs. Use when the user asks for a hook, video idea, scene-by-scene plan, storyboard, shot plan, captions, CTA, retention structure, ad structure, or short-form video planning. This skill is tool-neutral and focuses on creative planning, not video generation model prompts unless explicitly requested.
---

# Shorts Planner

Use this skill to turn rough topic details into a scene-by-scene short-form video plan. The skill is for planning the video, not choosing generation tools.

## Core Contract

- Lead with the actual plan, not generic marketing advice.
- If the user gives partial input, make reasonable assumptions and state them briefly.
- Separate facts from creative assumptions when user constraints are thin.
- Keep one central idea per video.
- Start close to the action; avoid slow setup.
- Optimize the first 1-2 seconds for curiosity, clarity, tension, or desire.
- Make every scene earn its place by advancing emotion, information, proof, escalation, or CTA.
- Use visual storytelling first. Captions support the scene; they should not carry all meaning.
- For organic videos, optimize for hook, retention, payoff, and loopability.
- For ads, optimize for audience pain/desire, product relevance, proof, clarity, and CTA.
- Do not invent unsupported product claims, medical claims, financial claims, guarantees, testimonials, or metrics.

## Request Classification

Classify the video before planning:

| User intent | Use |
| --- | --- |
| Funny, cute, satisfying, story, lifestyle, entertainment | Organic structure |
| Product, service, offer, sale, lead magnet, app install | Ad structure |
| Tutorial, explainer, science, facts, lessons | Educational structure |
| Before/after, transformation, demo | Demo/proof structure |
| User asks only for captions | Caption pass |
| User asks to improve an existing plan | Audit and rewrite pass |

When a request mixes organic and ad goals, choose a soft ad structure: entertainment hook first, product proof later, light CTA at the end.

## Required Inputs To Infer Or Ask

Prefer inferring instead of blocking. Ask only when the missing detail would materially change the plan.

- Topic, subject, product, or offer
- Target audience
- Video type: organic, ad, educational, demo, story, or mixed
- Primary goal: retention, awareness, clicks, sales, leads, education, comments, shares
- Platform: YouTube Shorts, TikTok, Instagram Reels, or unspecified short-form
- Length
- Tone
- Captions required or not
- CTA required or not
- Constraints: claims, brand, location, footage available, no voiceover, no music, single scene, etc.

## Structure Selection

### Organic Videos

Use:

```text
Hook -> Clear goal/problem -> Escalation/attempts -> Payoff/reveal -> Loopable ending
```

Good for cat videos, comedy, satisfying clips, curiosity videos, relatable moments, and short stories.

Rules:

- The first beat should create a question: "What is happening?" or "Will this work?"
- Use one clear goal or tension.
- Use 3-5 attempts, beats, reveals, or escalating moments when the format supports it.
- End with a satisfying payoff, twist, reveal, or emotional release.
- Prefer a loopable ending when the platform rewards rewatching.

### Ads

Use:

```text
Hook -> Problem/desire -> Product/solution -> Benefit/proof -> CTA
```

Rules:

- Open with the audience's pain, desire, identity, or visual interruption.
- Show the product in use early enough that the ad is clear.
- Use concrete, supportable benefits.
- Proof can be demonstration, comparison, user action, observable result, social proof, or specific feature.
- CTA must be direct but not louder than the proof.

### Educational Shorts

Use:

```text
Hook/question -> Wrong intuition/problem -> Explanation journey -> Aha moment -> Recall/CTA
```

Rules:

- Start with a surprising question, mistake, myth, or visible result.
- Keep explanation visual and scene-based.
- Use captions to chunk the idea, not to write paragraphs.
- End with a memorable takeaway.

### Demo/Proof Videos

Use:

```text
Before/problem -> Action/demo -> Proof moment -> Result -> CTA or loop
```

Rules:

- The proof moment must be visible.
- Avoid unsupported before/after claims.
- Show sequence clearly enough that viewers trust what they saw.

## Scene Plan Output

Use this format unless the user asks for another shape:

```markdown
**Video Strategy**
- Video type:
- Target audience:
- Main objective:
- Core hook:
- Core emotional trigger:
- Why viewers keep watching:
- Assumptions:

**Scene Plan**

Scene 1
Timestamp:
Purpose:
Visual:
Action:
Camera / framing:
Motion details:
Caption:
Audio:
Retention reason:

Scene 2
...

**Ending**
- Payoff or CTA:
- Loopability:
- Final viewer feeling:

**Quality Check**
- First 2 seconds:
- One clear idea:
- Visual progression:
- Payoff/CTA:
- Caption fit:
```

Keep scene count proportional to length:

- 6-10 seconds: 3-5 scenes
- 15-30 seconds: 5-8 scenes
- 31-60 seconds: 6-10 scenes
- 60-90 seconds: 8-12 scenes

## Caption Rules

If captions are requested:

- Use short captions, usually 3-9 words.
- Put the strongest caption in the first 1-2 seconds.
- Captions should create curiosity, tension, clarity, or payoff.
- Avoid full sentence subtitles unless the user asks for narration.
- Do not cover the most important visual action.
- For ads, captions should clarify the problem, benefit, proof, and CTA.
- For organic videos, captions should intensify suspense or reward, not explain the joke too early.

## Quality Bar

Before finalizing, check:

- Is the first scene interesting without context?
- Can a viewer understand the central idea in 2 seconds?
- Is there one clear subject/action/desire?
- Does each scene change the viewer's question, emotion, or knowledge?
- Is the ending satisfying or commercially useful?
- Are captions short enough to read instantly?
- Are product claims supportable?
- Is the plan platform-appropriate and feasible with the user's constraints?

## References

Read only when needed:

- `references/patterns.md`: reusable structures, hooks, scene formulas, and caption patterns.
- `references/output-templates.md`: stricter output templates for organic videos, ads, educational shorts, and caption-only tasks.
