# Copy Board

Stop shipping AI slop. Run every line through five expert reviewers first.

---

## The Problem

You ask AI to write landing page copy. It hands you "unlock your potential" and "revolutionary platform" wrapped in paragraphs that could belong to any company on earth.

You know it's bad. You edit it. It's still vague. You rewrite half of it. Now it's half-human, half-slop, and you've spent the time you were trying to save.

The issue isn't the model. It's the process. Without structure, AI defaults to filler.

## What Copy Board Does

Copy Board is a [Claude Code](https://docs.anthropic.com/en/docs/claude-code) skill that forces structure before writing and review before shipping.

It runs your copy through an operating system:

1. **Discovery** — Defines your audience, offer, conversion goal, and risk before a word is written
2. **Strategic Framework** — Builds a core promise, mechanism, proof stack, and trust boundary
3. **5-Pass Drafting** — Each pass has a job: coherence, truth hardening, compression, value intensification, scoring
4. **Five-Agency Board Review** — Five independent reviewers score the copy 0–5
5. **90+ Gate** — Copy ships only when it passes the weighted scoring threshold

No copy leaves the board under 90.

## The Five Reviewers

Each reviewer evaluates independently. They don't coordinate. They score, then the board aggregates.

| Reviewer | What They Evaluate |
|----------|-------------------|
| **Brand Strategist** | Memorability, distinction, narrative cohesion, voice consistency |
| **Direct Response Operator** | Measurable value, CTA strength, conversion architecture, friction |
| **Product Systems Communicator** | Mechanism clarity, logical sequencing, technical accuracy |
| **Trust & Compliance Team** | Claim defensibility, regulatory clarity, boundary language |
| **Experience Architect** | Simplicity, emotional clarity, cognitive load, pacing |

## Scoring

Scores are weighted. Trust carries the most weight because defensible copy is the foundation — everything else is built on it.

| Category | Weight | What It Measures |
|----------|--------|-----------------|
| Truth & Proof | 40% | Claim defensibility, regulatory clarity |
| Clarity & Compression | 35% | Mechanism clarity, cognitive load, simplicity |
| Alignment & Control | 25% | Brand distinction, conversion architecture |

If the score is below 90, the system iterates — identifying what failed and revising until it passes.

## What Gets Banned

Copy Board enforces a banned-word list. These patterns signal filler, not value:

- "Revolutionary", "Best-in-class", "Game-changer", "Next-generation"
- "Unlock", "Unleash", "Supercharge", "Skyrocket"
- "Seamless", "Frictionless" (unless describing a measured reduction)
- Fabricated benchmarks or ROI figures
- Timing absolutes without evidence
- Superlatives without proof

If a word doesn't earn its place, it gets cut.

## Install

```bash
git clone https://github.com/Chosen9115/copy-board.git /tmp/copy-board
cp -r /tmp/copy-board/skills/copy-board ~/.claude/skills/copy-board
rm -rf /tmp/copy-board
```

The skill is now available in all your Claude Code sessions.

## Usage

```bash
# Start the copywriting process
/copy-board

# Pass project context directly
/copy-board SaaS landing page for developer tools
/copy-board B2B homepage for compliance automation
/copy-board Product launch page for mobile app
```

Copy Board will walk you through discovery, build the strategic framework, draft, review, and score — all within a single session.

## What This Is Not

Copy Board is a structured prompt template — a skill file that runs inside Claude Code.

- It does not replace a professional copywriter for complex brand strategy
- It does not generate designs or layouts
- It does not guarantee conversion rates
- It does not provide legal or compliance advice

It produces structured, reviewed, scored copy. What you do with it is your call.

## Requirements

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) CLI installed and configured

## License

MIT
