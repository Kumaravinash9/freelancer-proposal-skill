# freelancer-proposal (Claude Code skill)

A Claude Code skill that writes short, high-conversion bids/proposals for freelance job posts (Freelancer.com, Upwork, etc.).

Given a job post, it drafts a personal proposal following a proven six-beat flow:

1. **Understand** — read the post, find what the client really wants built
2. **Greeting** — warm, personal opener
3. **Their pain point** — mirror the problem so they feel understood
4. **We can solve it** — a concrete plan that proves you read the post
5. **About us** — short, relevant proof (who + why you)
6. **Let's connect** — a low-friction call-to-action question

## Install

Copy this folder into your Claude Code skills directory:

```
~/.claude/skills/freelancer-proposal/
```

Then in Claude Code, type `/freelancer-proposal` and paste a job post, or just paste a job post and ask for a proposal.

## Files

| File | Purpose |
|------|---------|
| `SKILL.md` | The workflow and rules Claude follows. |
| `references/my-profile.md` | Your saved profile (brand, portfolio, proof, standard offer, default price/timeframe) — auto-filled into every proposal so you only supply the project. **Edit this with your own details.** |
| `references/tech-knowledge.md` | Per-domain tech pack (WordPress, React, backend, automation, AI/LLM, mobile, design, data, writing) so bids sound fluent. |
| `references/examples.md` | Worked example proposals, tone variants, and a follow-up template. |

## Usage

You supply **only the project details**; the skill writes the full proposal, auto-filling your about-me, portfolio, offer, and a fair price from `my-profile.md`.

```
/freelancer-proposal

New project: [paste the job post here]
— price £X, Y days   (optional; overrides the defaults)
```

## Customise it for yourself

Edit `references/my-profile.md` to replace the sample identity, positioning, proof points, standard offer, and defaults with your own. Everything else adapts automatically.
