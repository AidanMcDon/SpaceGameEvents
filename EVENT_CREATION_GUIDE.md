# Event Creation Guide for Tranq

This guide explains how to create event JSON files for Tranq. No coding experience required—just follow the template and fill in the blanks.

---

## Quick Overview

Each event is a JSON file with:
- **Title & Description** - What the player sees
- **Two Decisions** - Player choices
- **Outcomes** - What can happen (with probabilities)
- **Resource Changes** - What the player gains/loses

---

## File Structure

### Top-Level Fields

```json
{
  "eventTitle": "Event Name",
  "eventDescription": "What the player sees when the event appears",
  "minStarDistance": 1,
  "maxStarDistance": -1,
  "mainSpritePath": "path/to/image",
  "decisionTexts": ["Option A", "Option B"],
  "consequences": ["Outcome for A", "Outcome for B"],
  "decisions": [
    { ... decision 1 ... },
    { ... decision 2 ... }
  ]
}
```

### Field Details

| Field | Type | Purpose | Example |
|-------|------|---------|---------|
| `eventTitle` | String | Short name shown in UI | `"Barren Icy World"` |
| `eventDescription` | String | Long description player reads | `"A rocky planet covered in ice..."` |
| `minStarDistance` | Number | Earliest this event can occur (1 = early, higher = later). Use 1 for common events | `1` |
| `maxStarDistance` | Number | Latest this event can occur. Use -1 for "any time" | `-1` |
| `mainSpritePath` | String | Path to the event's image (Resources folder). Leave empty `""` for no image | `"Events/Asteroids/asteroid_field"` |
| `decisionTexts` | Array | Two button labels (player sees these) | `["Harvest Ice", "Study from Orbit"]` |
| `consequences` | Array | Two short outcome messages (shown in results screen) | `["You refine extra fuel.", "You gather valuable data."]` |
| `decisions` | Array | Two decision objects (contains outcomes) | See section below |

---

## Decisions & Outcomes

Each decision can have **multiple outcomes** with different probabilities.

### Simple Decision (Single Outcome)

```json
{
  "outcomes": [
    {
      "probability": 1.0,
      "resourceChanges": { "keys": ["fuel"], "values": [2] },
      "consequenceText": "You gain 2 fuel."
    }
  ]
}
```

### Complex Decision (Multiple Outcomes)

```json
{
  "outcomes": [
    {
      "probability": 0.6,
      "resourceChanges": { "keys": ["fuel"], "values": [3] },
      "consequenceText": "Great harvest! You gain 3 fuel."
    },
    {
      "probability": 0.3,
      "resourceChanges": { "keys": ["fuel"], "values": [1] },
      "consequenceText": "Modest harvest. You gain 1 fuel."
    },
    {
      "probability": 0.1,
      "resourceChanges": { "keys": ["parts"], "values": [-1] },
      "consequenceText": "Your equipment breaks. Lose 1 part."
    }
  ]
}
```

### Key Points

- **Probability**: Number from 0 to 1 representing chance (0.6 = 60%)
  - The higher the number, the more likely that outcome
  
- **resourceChanges**: What the player gains/loses
  - `"keys"`: Array of resource names
  - `"values"`: Array of amounts (positive = gain, negative = lose)
  - **Must have same length** (if 2 keys, must have 2 values)

- **consequenceText**: Story text shown when this specific outcome happens
  - Make it flavorful and match the probability (rare events should have dramatic text)

---

## Available Resources

Use these exact names in `resourceChanges`:

| Resource | What It Is | Notes |
|----------|-----------|-------|
| `hull` | Ship's structural integrity | Goes red when <10% health |
| `fuel` | Energy for travel | Essential for survival |
| `crew` | Number of crew members | Affects certain events |
| `currency` | Credits (money) | Trade and research |
| `explosives` | Explosive charges | Used in combat/mining |
| `energy` | Power core charge | Goes red when ±9 |
| `parts` | Ship components | Used for repairs/upgrades |

---

## Best Practices (from Well-Designed Events)

### 1. **Make Risky Decisions Actually Risky**

Good: Blast path might destroy your ship
```json
{
  "probability": 0.2,
  "resourceChanges": { "keys": ["explosives", "hull"], "values": [-2, -10] },
  "consequenceText": "Chain reaction! You barely escape with your life."
}
```

Bad: Safe option that's also the best option
```json
{ "probability": 1.0, "resourceChanges": { "keys": ["fuel"], "values": [10] } }
```

### 2. **Multiple Outcomes Feel More Alive**

Use 2-3 outcomes per decision:
- 1 outcome = boring (outcome is guaranteed)
- 2-3 outcomes = tension (player doesn't know what happens)
- 4+ outcomes = confusing (too many possibilities)

### 3. **Probabilities Should Match Story**

If outcome is "lucky find" → low probability (0.2)
If outcome is "expected result" → high probability (0.6+)
If outcome is "disaster" → low probability (0.1-0.2)

### 4. **Balance Risk vs Reward**

Safe option: Small guaranteed gain
Risky option: Big potential gain OR big potential loss

Bad: One choice is always better
Good: Each choice has trade-offs

---

## Complete Example

**Asteroid Belt - Dense Cluster**

```json
{
  "eventTitle": "Dense Cluster",
  "eventDescription": "A tightly packed cluster of asteroids blocks your path. You must choose: blast through or carefully navigate.",
  "minStarDistance": 2,
  "maxStarDistance": -1,
  "mainSpritePath": "Events/Asteroids/asteroid_field",
  "decisionTexts": ["Blast a Path", "Careful Drift"],
  "consequences": ["Explosions clear the way.", "Slow progress costs fuel."],
  "decisions": [
    {
      "outcomes": [
        {
          "probability": 0.6,
          "resourceChanges": { "keys": ["explosives"], "values": [-2] },
          "consequenceText": "You detonate explosives, clearing a path. Debris narrowly misses."
        },
        {
          "probability": 0.2,
          "resourceChanges": { "keys": ["explosives", "parts"], "values": [-2, 2] },
          "consequenceText": "The blast reveals salvageable parts in the rubble."
        },
        {
          "probability": 0.2,
          "resourceChanges": { "keys": ["explosives", "hull"], "values": [-2, -10] },
          "consequenceText": "Chain reaction of volatile asteroids. You're lucky to escape alive."
        }
      ]
    },
    {
      "outcomes": [
        {
          "probability": 0.7,
          "resourceChanges": { "keys": ["fuel"], "values": [-1] },
          "consequenceText": "Careful navigation burns minimal fuel."
        },
        {
          "probability": 0.3,
          "resourceChanges": { "keys": ["fuel"], "values": [-2] },
          "consequenceText": "The drift takes longer than expected. More fuel consumed."
        }
      ]
    }
  ]
}
```

---

## Copy-Paste Template

```json
{
  "eventTitle": "[Event Name]",
  "eventDescription": "[What happens in this event - 1-3 sentences]",
  "minStarDistance": [1-9999],
  "maxStarDistance": -1,
  "mainSpritePath": "[path/to/image or empty string]",
  "decisionTexts": ["[Choice A]", "[Choice B]"],
  "consequences": ["[Result message A]", "[Result message B]"],
  "decisions": [
    {
      "outcomes": [
        {
          "probability": 0.6,
          "resourceChanges": { "keys": ["resource1"], "values": [amount] },
          "consequenceText": "[What happens - most likely outcome]"
        },
        {
          "probability": 0.4,
          "resourceChanges": { "keys": ["resource2"], "values": [-amount] },
          "consequenceText": "[What happens - alternative outcome]"
        }
      ]
    },
    {
      "outcomes": [
        {
          "probability": 1.0,
          "resourceChanges": { "keys": ["resource1"], "values": [amount] },
          "consequenceText": "[What happens for choice B]"
        }
      ]
    }
  ]
}
```

---

## Common Patterns

### Discovery (Gain Something)
```json
{
  "probability": 0.4,
  "resourceChanges": { "keys": ["currency"], "values": [20] },
  "consequenceText": "Valuable data discovered."
}
```

### Problem (Lose Something)
```json
{
  "probability": 0.2,
  "resourceChanges": { "keys": ["hull"], "values": [-15] },
  "consequenceText": "Ship takes damage."
}
```

### Trade-Off (Lose One, Gain Another)
```json
{
  "probability": 0.5,
  "resourceChanges": { "keys": ["fuel", "currency"], "values": [-2, 10] },
  "consequenceText": "You spend fuel to gather valuable data."
}
```

### Multiple Changes (Complex Outcome)
```json
{
  "probability": 0.3,
  "resourceChanges": { "keys": ["explosives", "parts", "fuel"], "values": [-1, 2, -1] },
  "consequenceText": "Risky salvage operation costs explosives and fuel, but gains parts."
}
```

---

## Tips for Writers

1. **Keep descriptions under 200 characters** - They appear in UI
2. **Match tone to resource** - Fuel loss = danger, Currency gain = discovery
3. **Probabilities don't need to sum exactly to 1.0** - Use 0.95 or 1.05 if needed, engine is forgiving
4. **Test outcomes mentally** - Does the story make sense? Does the risk match the reward?
5. **Think Star Trek** - What would happen in an episode? Make it dramatic but believable.

---

## Common Mistakes to Avoid

❌ **Same probability for all outcomes**
```json
{ "probability": 0.33 },
{ "probability": 0.33 },
{ "probability": 0.33 }
```
✅ **Varied probabilities to match story**
```json
{ "probability": 0.6 },   // Most likely
{ "probability": 0.3 },   // Less likely
{ "probability": 0.1 }    // Rare/dramatic
```

---

❌ **Mismatched keys and values**
```json
"keys": ["fuel", "hull"], "values": [5]  // ERROR: 2 keys, 1 value
```
✅ **Matching counts**
```json
"keys": ["fuel", "hull"], "values": [5, -10]  // OK: 2 keys, 2 values
```

---

❌ **Unclear consequence text**
```json
"consequenceText": "Something happens."
```
✅ **Specific, flavorful text**
```json
"consequenceText": "Your crew discovers frozen water deposits. Excellent fuel source."
```

---

## File Location

Save new events in: `Assets/Resources/Events/[category]/[variant#].json`

Categories:
- `planet/` - Planetary encounters
- `asteroid_belt/` - Asteroid field encounters
- `unknown_ship/` - Derelict ship encounters
- `space_anomaly/` - Strange phenomena
- `enemy_contact/` - Combat situations

Example: `Assets/Resources/Events/planet/variant5.json`

---

**Questions? Check existing well-designed events:**
- `Events/asteroid_belt/variant4.json` ← Good risk/reward balance
- `Events/planet/variant3.json` ← Good outcome variety
