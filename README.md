# viral-video-storytelling

An agent skill that enforces a **mandatory 5-stage viral storytelling pre-production gate** (`Stop → Stay → Feel → Finish → Send`) before scripting, recording, generating AI video, editing, or rendering any video.

Built from Tuan Le (`@tuanle`)'s *A Masterclass On The Psychology Behind Addictive Storytelling* (4B+ views; Chinese edition by `@ChrisHKAI`: [x.com/ChrisHKAI/status/2127613527317962873](https://x.com/ChrisHKAI/status/2127613527317962873)).

## Why This Skill Exists

High production value alone does not produce likes, shares, or retention. A polished product demo or episodic lore video with weak narrative hooks routinely stalls at 200–400 views and near-zero likes.

This skill blocks production until a video passes **all 5 psychological gates**:

| Stage | Target | Core Gate Requirement |
|---|---|---|
| **1. Stop (0.5s)** | Thumb stop | Steal a proven format (*Format Steal*) + inject an unexpected twist; zero black fade-in at 0.0s |
| **2. Stay (0–2s)** | Retention | Zero product hard-sell in 0–2s; open a curiosity *Information Gap* held until the payoff; orient Where/Who/Tone/Focus in 1s |
| **3. Feel** | Immersion | Viewer is the protagonist; peel down to *Layer-3* emotional truth (Means-End Chain); pass the Eyes-Closed Visual Test |
| **4. Finish** | Completion | Strictly chain beats with **BUT / THEREFORE** (zero *"and then"*); fire every Chekhov's Gun; dynamic emotional arc; zero dead frames |
| **5. Send** | Likes & Shares | Act as the viewer's Wingman: 1-sentence friend-forward test + high-arousal emotion (humor/surprise/awe/mischief) + comment catalyst |

## Files

- `SKILL.md` — Mandatory pre-production gate rules, 5-Stage Gate Card template, rewrite loop, and post-cut checks.
- `references/psychology-and-examples.md` — Underlying psychology citations, real case studies, and Before/After rewrites.

## Install

```bash
# Clone directly into your skills directory
git clone git@github.com:baryon/viral-video-storytelling.git ~/.agents/skills/viral-video-storytelling
```

Or install via the skills CLI:

```bash
npx skills add baryon/viral-video-storytelling
```

## Updating

Because `~/.agents/skills/viral-video-storytelling` is a Git repository, edit `SKILL.md` or `references/` and `git commit && git push` anytime to keep your workflow versioned and reusable across machines.
