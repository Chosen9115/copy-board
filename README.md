# Copy Board

A Claude Code skill that simulates **five elite copywriting agencies** reviewing your copy before it ships. No AI slop. No hype. Just strategic, conversion-focused, defensible copy that scores 90+ or doesn't leave the board.

## What It Does

Copy Board runs your website and landing page copy through a structured operating system:

1. **Mandatory Discovery** — Forces you to define audience, offer, conversion goals, and risk before a single word is written
2. **Concepto Rector** — Builds a strategic framework: core promise, mechanism, proof stack, and trust boundary
3. **Site Map & CTA Architecture** — Maps the page structure and conversion flow
4. **5-Pass Drafting** — Strategic coherence → Truth hardening → Clarity compression → Value intensification → Board scoring
5. **Five-Agency Board Review** — Five independent expert reviewers score the copy 0–5:
   - **Brand Strategist** — Memorability, distinction, narrative cohesion
   - **Direct Response Operator** — Measurable value, ROI clarity, CTA strength
   - **Product Systems Communicator** — Mechanism clarity, logical sequencing
   - **Trust & Compliance Team** — Claim defensibility, regulatory clarity
   - **Experience Architect** — Simplicity, emotional clarity, cognitive load

Copy must score **≥ 90 (weighted)** to ship. If it doesn't, it iterates.

## Install

```bash
# Clone and copy to your Claude Code skills directory
git clone https://github.com/Chosen9115/copy-board.git /tmp/copy-board
cp -r /tmp/copy-board/skills/copy-board ~/.claude/skills/copy-board
rm -rf /tmp/copy-board
```

That's it. The skill is now available in all your Claude Code sessions.

## Usage

```bash
# Start the copywriting process
/copy-board

# With project context
/copy-board SaaS landing page for developer tools
/copy-board B2B homepage for compliance automation
/copy-board Product launch page for mobile app
```

## Scoring System

| Category | Weight | What It Measures |
|----------|--------|-----------------|
| Truth & Proof | 40% | Claim defensibility, regulatory clarity |
| Clarity & Compression | 35% | Mechanism clarity, cognitive load, simplicity |
| Alignment & Control | 25% | Brand distinction, conversion architecture |

## Banned From Copy

- "Revolutionary", "Best-in-class", "Game-changer"
- "Unlock", "Unleash", "Supercharge", "Skyrocket"
- "Seamless", "Frictionless" (unless measured)
- Fabricated benchmarks or ROI
- Timing absolutes without proof
- Superlatives without evidence

## Requirements

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) CLI installed and configured

## License

MIT
