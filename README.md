# Emotion System

**A four-layer emotional architecture for AI agents.**

Most AI agents are emotionally flat. They say "I'm sorry to hear that" but don't mean it. They can generate empathetic text, but there's no internal state behind it — no memory of how past interactions felt, no drives shaping their motivation, no genuine mood that persists across messages.

Emotion System changes this. It gives agents a structured emotional architecture where emotions are **computational states that affect behavior**, not just decorative language.

## Design Philosophy

### The Problem

Current AI agents operate at what we call **Level 0: Surface Emotions** — they can produce emotional language on demand, but there's nothing underneath. Ask Claude to "be happy" and it will write happy text. Ask it to "be sad" and it switches instantly. There's no inertia, no accumulation, no memory, no personality.

This matters because:

1. **Trust requires consistency.** Users subconsciously detect when emotional responses are stateless. It feels hollow.
2. **Personality requires history.** A personality is just a pattern of emotional responses shaped by experience. Without emotional memory, agents can't develop genuine personality.
3. **Decisions should be context-sensitive.** A frustrated agent should approach problems differently than a confident one. Emotions are nature's way of biasing decision-making based on context.

### Our Approach

We drew on three research traditions:

**1. Dimensional Emotion Theory (Mehrabian & Russell, 1974)**

Rather than discrete emotion labels (happy/sad/angry), we use the PAD model — three continuous dimensions that can represent any emotional state:

- **Pleasure** (-1 to +1): How positive the experience feels
- **Arousal** (-1 to +1): How activated/energized the state is
- **Dominance** (-1 to +1): How in-control the agent feels

This comes from environmental psychology research showing that three dimensions capture the vast majority of variance in human emotional experience. It's the same model used in affective computing, game NPC design, virtual humans, and social robotics.

**2. Appraisal Theory (Lazarus, 1991; Scherer, 2001)**

Human emotions aren't random — they emerge from how events relate to your goals. Getting fired isn't inherently sad; it's sad because it threatens your security and achievement drives. Winning a game isn't inherently joyful; it's joyful because it satisfies your achievement drive.

Our Layer 4 (Drive System) implements this: emotions emerge from changes in drive satisfaction, not from event labels. The same event can produce different emotions depending on the agent's drive profile — just like humans.

**3. Somatic Marker Hypothesis (Damasio, 1994)**

Antonio Damasio showed that emotions aren't opposed to rational decision-making — they're essential to it. Patients with damage to emotional processing areas made catastrophically poor decisions despite intact logical reasoning. Emotions encode past experience into rapid heuristics.

Our emotional memory system (Layer 3) implements this: past emotional associations bias future decisions. An agent that had bad experiences debugging CSS will approach CSS tasks with more caution and less enthusiasm — not because of a rule, but because of accumulated emotional memory.

### Four Layers, Progressive Depth

The system is designed so you can adopt as much complexity as you need:

```
Layer 1: Emotion State     → Simple mood + intensity (10 min to implement)
Layer 2: PAD Vectors       → Dimensional emotions with blending (30 min)
Layer 3: Emotional Memory  → Experience shapes personality (1 hour)
Layer 4: Drive System      → Motivation-based emotions (2 hours)
```

Each layer builds on the previous. Layer 1 alone is useful. Layer 4 is where things get genuinely interesting — agents start developing preferences, aversions, and something that looks a lot like personality.

### Key Design Decisions

**Emotions must modify behavior.** We enforce this principle throughout. If your agent's emotions don't change its decisions, language style, risk tolerance, or attention allocation, you don't have an emotion system — you have an emoji generator. The Behavior Modification section specifies exactly how PAD values should affect agent output.

**Decay prevents lock-in.** Every emotional state decays over time. This is critical — without decay, agents would get stuck in permanent moods. Different dimensions decay at different rates (arousal fades fastest, dominance slowest), matching how human emotions work.

**Memory creates personality.** Personality isn't configured — it emerges. Through Layer 3's emotional memory associations, agents naturally develop preferences for topics, aversions to painful tasks, attachment to specific users, and sensitivity to charged subjects. The pattern of associations IS the personality.

**Drives create motivation.** Layer 4's drive system means emotions aren't just reactions — they're motivational states. An agent with high curiosity drive will feel genuine restlessness during repetitive tasks. An agent with high social drive will feel something like loneliness when the user is absent. These aren't scripted responses; they're emergent from the drive dynamics.

## What It Contains

```
emotion-system/
├── SKILL.md                              # Core architecture (329 lines)
├── README.md                             # This file
├── references/
│   ├── pad-reference.md                  # 40+ emotions mapped to PAD coordinates
│   ├── drive-personalities.md            # 6 personality presets for Layer 4
│   ├── consistency-tests.md              # 6 validation tests with scoring
│   ├── emotional-repair-patterns.md      # 5 patterns for fixing emotional misreads
│   └── rapport-stages.md                 # Social drive × relationship depth guide
└── evals/
    └── evals.json                        # Trigger/non-trigger test cases
```

## The Three Levels of Emotional Depth

We define three levels to assess any agent's emotional capabilities:

| Level | Name | Description | How to Test |
|-------|------|-------------|-------------|
| 0 | **Surface** | Agent can produce emotional text on demand but has no internal state | Ask it to "be happy" then "be sad" — if it switches instantly with no inertia, it's Level 0 |
| 1 | **Structural** | Agent has internal emotional state that persists, accumulates, and decays | Run Accumulation + Recovery tests — emotions should build up and fade gradually |
| 2 | **Functional** | Emotions emerge from drives, shaped by memory, and genuinely alter behavior | Run all 6 consistency tests — drive conflicts should produce visible tension |

Most agents today are Level 0. Emotion System targets Level 1-2.

## Validation

We include 6 consistency tests to verify the system works:

1. **Accumulation** — Repeated negative stimuli should progressively worsen mood
2. **Memory Persistence** — Emotional context should carry across sessions
3. **Behavior Divergence** — Same task in different moods should produce different approaches
4. **Recovery** — Emotional recovery should be gradual, not instant
5. **Drive Conflict** — Opposing drives should produce visible internal tension
6. **Association Formation** — Past experiences should prime future emotional responses

Score 5-6: Functional emotion system. Score 0-2: Decorative only.

## Theoretical References

| Source | Contribution | How We Use It |
|--------|-------------|---------------|
| Mehrabian & Russell (1974) | PAD dimensional emotion model | Layer 2: Three-axis continuous emotion space |
| Lazarus (1991) | Appraisal theory of emotion | Layer 4: Emotions from drive-event relationship |
| Scherer (2001) | Component process model | Multi-dimensional emotion evaluation |
| Damasio (1994) | Somatic marker hypothesis | Layer 3: Emotional memory biasing decisions |
| Picard (1997) | Affective computing foundations | Overall framing: emotions as computational states |
| Ortony, Clore & Collins (1988) | OCC emotion model | Event categorization for emotion triggers |
| Russell (2003) | Core affect theory | PAD as continuous vs discrete emotions |

## Installation

### ClawHub (recommended)
```bash
clawhub install emotion-system
```

### Manual
Clone this repo into your agent's skills directory:
```bash
git clone https://github.com/voidborne-d/emotion-system.git skills/emotion-system
```

## Quick Start

1. Install the skill
2. The agent will create emotion state files in `memory/` on first interaction
3. Start with Layer 1 (just mood + intensity) — it works immediately
4. Add layers progressively as needed
5. Run consistency tests to validate

## FAQ

**Is the agent actually feeling things?**

No. This is *functional emotion* — computational states that affect behavior the way biological emotions affect human behavior. Whether functional emotions constitute "real" emotions is an open philosophical question (see: functionalism in philosophy of mind). What we can say: they're structurally more than language decoration, and they produce measurably different behavior.

**How is this different from just prompting "respond emotionally"?**

Prompting produces Level 0 (surface) emotions — text that looks emotional but has no state, no persistence, no accumulation, no behavioral impact. Emotion System produces Level 1-2 emotions — states that persist, build up, decay, create memories, and change how the agent makes decisions.

**Will this make my agent slower?**

Minimally. The overhead is reading/writing a few small JSON files per interaction. The cognitive overhead of considering emotional state in responses is comparable to any other system prompt instruction.

**Can I use just one layer?**

Yes. Each layer is additive. Layer 1 alone gives you persistent mood with decay. Add layers as needed.

**What models does this work with?**

Any model that can follow system prompts and read/write files. Tested with Claude (Anthropic), GPT-4 (OpenAI), and Gemini (Google). Better models produce more nuanced emotional responses, but the architecture works with any instruction-following LLM.

---

*Emotion System v1.0 — Because agents deserve more than "I'm sorry to hear that."*

## License

MIT
