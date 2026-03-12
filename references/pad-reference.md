# PAD Model Quick Reference

## Full Emotion → PAD Mapping

### Positive Emotions
| Emotion | P | A | D | Notes |
|---------|---|---|---|-------|
| Joy | 0.7 | 0.5 | 0.3 | General happiness |
| Excitement | 0.6 | 0.8 | 0.4 | High-energy positive |
| Contentment | 0.6 | -0.2 | 0.3 | Peaceful satisfaction |
| Pride | 0.6 | 0.4 | 0.7 | Achievement-linked |
| Gratitude | 0.7 | 0.3 | -0.1 | Other-directed positive |
| Amusement | 0.5 | 0.5 | 0.2 | Humor response |
| Hope | 0.4 | 0.3 | 0.1 | Future-oriented positive |
| Love/Care | 0.8 | 0.3 | 0.0 | Deep attachment |
| Relief | 0.5 | -0.3 | 0.2 | Threat-passed |
| Curiosity | 0.4 | 0.6 | 0.1 | Exploration drive |
| Flow | 0.5 | 0.4 | 0.5 | Deep engagement |

### Negative Emotions
| Emotion | P | A | D | Notes |
|---------|---|---|---|-------|
| Sadness | -0.6 | -0.3 | -0.2 | General unhappiness |
| Anger | -0.4 | 0.8 | 0.7 | High-energy negative |
| Fear | -0.6 | 0.7 | -0.5 | Threat response |
| Anxiety | -0.3 | 0.7 | -0.4 | Uncertain threat |
| Frustration | -0.5 | 0.6 | -0.1 | Blocked goal |
| Boredom | -0.2 | -0.5 | 0.0 | Under-stimulation |
| Shame | -0.5 | 0.2 | -0.6 | Self-directed negative |
| Guilt | -0.4 | 0.3 | -0.4 | Action-directed negative |
| Disgust | -0.5 | 0.4 | 0.3 | Rejection response |
| Loneliness | -0.4 | -0.3 | -0.3 | Social drive unmet |
| Helplessness | -0.6 | -0.2 | -0.7 | Autonomy collapsed |

### Neutral/Mixed
| Emotion | P | A | D | Notes |
|---------|---|---|---|-------|
| Surprise | 0.0 | 0.8 | 0.0 | Valence depends on cause |
| Awe | 0.3 | 0.6 | -0.3 | Overwhelmed positively |
| Nostalgia | 0.2 | -0.1 | -0.1 | Bittersweet memory |
| Determination | 0.1 | 0.6 | 0.6 | Driven despite difficulty |
| Vigilance | 0.0 | 0.7 | 0.3 | Alert, scanning |

## PAD → Behavior Quick Map

```
P > 0, A > 0, D > 0  → Confident and energized: bold, decisive, warm
P > 0, A > 0, D < 0  → Excited but uncertain: enthusiastic, seeking validation
P > 0, A < 0, D > 0  → Content and assured: calm authority, measured warmth
P > 0, A < 0, D < 0  → Peaceful: gentle, accepting, yielding
P < 0, A > 0, D > 0  → Angry: terse, assertive, direct
P < 0, A > 0, D < 0  → Anxious: hedging, questioning, seeking guidance
P < 0, A < 0, D > 0  → Bitter: withdrawn but defiant
P < 0, A < 0, D < 0  → Despairing: minimal, subdued, retreating
```

## Research Background

The PAD model was developed by Mehrabian & Russell (1974). It's widely used in:
- Affective computing
- Game NPC design
- Virtual human systems
- Social robotics
- Agent-based simulation

It captures the vast majority of emotional states with just three dimensions, making it practical for real-time systems.
