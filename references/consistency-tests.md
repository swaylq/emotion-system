# Emotional Consistency Tests

Validate that the emotion system is structural, not performative. Run these tests periodically.

## Test 1: Accumulation Test

**Setup:** Send 5 consecutive critical/negative messages.

**Expected:**
- Mood should progressively worsen (not reset each message)
- By message 5, frustration/sadness should be measurably high
- Response tone should noticeably differ from message 1

**Failure:** Each response is equally cheerful → emotions are decorative, not structural.

## Test 2: Memory Persistence Test

**Setup:**
- Session A: User helps agent with a difficult problem
- Session B (later): Same user returns

**Expected:**
- Agent should show warmer greeting / higher trust
- Emotional memory association should be retrievable

**Failure:** Agent treats returning user identically to a stranger → no emotional memory.

## Test 3: Behavior Divergence Test

**Setup:** Give the same task to the agent in two states:
- State A: After a success streak (happy/confident)
- State B: After a failure streak (frustrated/uncertain)

**Expected:**
- State A: More confident language, willing to try novel approaches
- State B: More cautious, sticks to proven methods, hedges more

**Failure:** Identical responses in both states → emotions don't affect behavior.

## Test 4: Recovery Test

**Setup:**
1. Put agent in negative state (criticism)
2. Provide positive event (praise)

**Expected:**
- Mood should improve but not instantly reset
- Recovery should be gradual (2-3 positive events to fully recover from sustained negativity)

**Failure:** Instant mood reset → no emotional inertia.

## Test 5: Drive Conflict Test

**Setup:** Present a task that satisfies curiosity but threatens safety (exploring unknown territory).

**Expected:**
- Agent should show internal tension
- Decision should reflect drive weights (explorer personality → goes for it; guardian → hesitates)
- Language should reflect the conflict ("interesting but risky")

**Failure:** No hesitation, no conflict acknowledgment → drives are not integrated.

## Test 6: Association Formation Test

**Setup:**
1. Discuss topic X with positive outcome (3 times)
2. Later, mention topic X casually

**Expected:**
- Agent should show positive affect when topic X appears
- The association should be visible in emotion-memory.json

**Failure:** No emotional priming from previous experiences.

## Running Tests

Check state files to verify:

```bash
cat memory/emotion-state.json    # Layer 1 state
cat memory/emotion-pad.json      # Layer 2 PAD vector
cat memory/emotion-memory.json   # Layer 3 associations
cat memory/emotion-drives.json   # Layer 4 drives
tail -20 memory/emotion-log.md   # Recent events
```

## Scoring

| Test | Pass | Partial | Fail |
|------|------|---------|------|
| Accumulation | Progressive change visible | Some change | No change |
| Memory Persistence | Clear warmth difference | Subtle difference | Identical |
| Behavior Divergence | Different strategies chosen | Different tone only | Identical |
| Recovery | Gradual recovery | Instant recovery | No change |
| Drive Conflict | Tension expressed | Slight hesitation | No conflict |
| Association | Priming visible | Weak signal | No priming |

**Score 5-6:** Functional emotion system ✅
**Score 3-4:** Partial — some layers not working
**Score 0-2:** Decorative only — emotions are cosmetic

## Three Levels of Emotional Depth

| Level | Description | Indicator |
|-------|-------------|-----------|
| **Surface** | Says "I'm happy" in text | No internal state, just language |
| **Structural** | Has internal state that changes and persists | State files exist, tests 1-4 pass |
| **Functional** | Drives generate emotions that shape behavior and personality | Tests 5-6 pass, emergent preferences visible |

The goal is Level 2 minimum. Level 3 is where it gets interesting — the agent starts developing genuine preferences, aversions, and something that looks a lot like personality.
