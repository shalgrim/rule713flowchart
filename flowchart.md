# Rule 7.13 Flowchart - Runner Leaving Early
## Little League (Major) and Minor League Only

## 🚨 THREE CRITICAL POINTS UMPS FORGET:

1. **If ANY runner leaves early, ALL runners are affected** (not just the one who left)
2. **PLATE UMPIRE determines the base value of the hit** (single, double, triple, HR)
3. **Hit value ONLY** - ignore errors, overthrows, extra bases (don't reward the offense!)

---

```mermaid
flowchart TD
    Start([Umpire drops red flag<br/>Runner left early!]) --> WhatHappened{What did<br/>batter do?}

    WhatHappened -->|No hit<br/>No swing or miss| NoHit[Batter didn't hit]
    WhatHappened -->|Bunt or<br/>infield hit| Bunt[Bunt/Infield Hit]
    WhatHappened -->|Clean hit<br/>to outfield| CleanHit[Clean Hit]
    WhatHappened -->|Walk or HBP| Walk[Walk/HBP]

    NoHit --> PlayMade{Was play made<br/>on runner?}
    PlayMade -->|Yes, tagged out| Out1[Runner is OUT<br/>Out stands]
    PlayMade -->|No, reached safely| Return1[Runner returns to<br/>original base<br/>NO OUT]

    Bunt --> BasesLoaded{Bases<br/>loaded?}
    BasesLoaded -->|YES| Crazy[🚨 THE CRAZY RULE! 🚨<br/>All runners advance 1 base<br/>EXCEPT runner from 3rd<br/>That runner REMOVED<br/>NO RUN scores<br/>NO OUT charged]
    BasesLoaded -->|NO| BuntNormal[Apply normal rules<br/>See chart below]

    CleanHit --> HitType{What type<br/>of hit?}
    HitType -->|Single| Single[Advance to nearest<br/>unoccupied base<br/>See examples]
    HitType -->|Double| Double[Limited advancement<br/>See examples]
    HitType -->|Triple or HR| Triple[Everyone SCORES!<br/>Leaving early doesn't matter]

    Walk --> WalkRule[Everyone advances<br/>1 base including<br/>run from 3rd]

    style Crazy fill:#ff6b6b,stroke:#c92a2a,stroke-width:4px,color:#fff
    style Start fill:#4dabf7,stroke:#1971c2,stroke-width:2px
    style Triple fill:#51cf66,stroke:#2f9e44,stroke-width:2px
```

## Quick Reference Chart

### If Batter Doesn't Hit (no swing or miss)
| Play Made? | Runner Out? | Result |
|------------|-------------|---------|
| Yes | Yes | **OUT STANDS** |
| No | No | **Return to original base, no out** |

### If Batter Hits Ball (normal situations)

#### Single/Error (Batter to 1st)
| Original Base | Result |
|---------------|---------|
| 1st alone | → 2nd |
| 2nd alone | → Stays 2nd |
| 3rd alone | → Stays 3rd |
| 1st & 2nd | → 2nd & 3rd |
| 1st & 3rd | → 1st to 2nd, 3rd stays |
| 2nd & 3rd | → Both stay |

#### Double (Batter to 2nd)
| Original Base | Result |
|---------------|---------|
| 1st alone | → 3rd (not home!) |
| 2nd alone | → 3rd (not home!) |
| 3rd alone | → Stays 3rd |
| 1st & 2nd | → 1st to 3rd, 2nd scores |
| 1st & 3rd | → 1st to 3rd, 3rd scores |
| 2nd & 3rd | → 2nd to 3rd, 3rd scores |
| Bases loaded | → 2nd & 3rd score, 1st to 3rd |

#### Triple or Home Run
**EVERYONE SCORES!** Leaving early doesn't matter.

### 🚨 THE CRAZY RULE - Bases Loaded + Bunt/Infield Hit

**Situation:** Bases loaded, runner(s) left early, batter bunts or hits ball in infield and reaches 1st safely.

**What Happens:**
1. Runner from 1st → 2nd ✅
2. Runner from 2nd → 3rd ✅
3. Runner from 3rd → **REMOVED** ❌
4. Batter → 1st ✅
5. **NO RUN SCORES** ❌
6. **NO OUT CHARGED** (just removed)

**Exception:** If there's a putout that creates an open base, runner from 3rd returns to 3rd.

## Umpire Procedure

### Before Pitch
1. Watch runners' feet
2. Have red flag/handkerchief ready

### During Pitch
3. **Drop flag immediately** when **ANY** runner leaves early
4. Continue watching play
5. Remember which runner(s) left early (for your records)

### After Play
6. **PLATE UMPIRE determines base value of hit:**
   - Single, double, triple, or HR
   - **Base on BATTER'S HIT only** (ignore errors, overthrows, extra bases)
   - This is a judgment call by plate umpire

7. Apply advancement based on hit value:
   - No hit? → Return runner or out stands
   - Bunt/infield hit? → Check if bases loaded
   - Clean hit? → Apply advancement limits
   - Triple/HR? → Everyone scores
   - Walk/HBP? → Everyone advances

8. **If bases loaded + bunt/infield hit:**
   - Announce: "Runner from third is REMOVED"
   - Place other runners
   - NO run scores
   - NO out charged

### Key Reminders
- ✋ **Drop flag IMMEDIATELY** when **ANY** runner leaves early
- 🚨 **If ONE runner leaves early, treat as if ALL runners left early**
- 📍 Remember the original base of each runner
- 🏃 Play continues - don't call time
- ⚾ **PLATE UMP determines hit value** (not base umps)
- 🛑 **Hit value only** - ignore errors, overthrows, wild throws
- ⚖️ Don't reward offense beyond what batter "earned"

## Common Mistakes

❌ **Wrong:** Calling the runner out automatically
✅ **Right:** Runner returns to base if not put out

❌ **Wrong:** Letting runner from 3rd score on bases-loaded bunt
✅ **Right:** Runner is REMOVED, no run scores

❌ **Wrong:** Not dropping flag immediately
✅ **Right:** Drop flag as soon as violation occurs

❌ **Wrong:** Forgetting triple/HR exemption
✅ **Right:** Everyone scores on triple/HR regardless

❌ **Wrong:** Only applying rule to runner who left early
✅ **Right:** If ANY runner leaves early, ALL runners affected

❌ **Wrong:** Letting runners advance on overthrow after violation
✅ **Right:** Advancement based on HIT VALUE only (plate ump's call)

❌ **Wrong:** Base ump determining if it's a single vs. double
✅ **Right:** PLATE UMPIRE makes the hit value call

## Examples in Action

### Example 1: Runner on 2nd leaves early, clean double
- **Original:** R2
- **Hit:** Double
- **Normal:** R2 would score
- **With violation:** R2 → 3rd only (can't score)

### Example 2: Bases loaded, any runner leaves early, batter bunts
- **Original:** R1, R2, R3
- **Hit:** Bunt, batter safe at 1st
- **Result:**
  - R1 → 2nd ✅
  - R2 → 3rd ✅
  - R3 → REMOVED ❌
  - Batter → 1st ✅
  - Score: 0 runs
  - Outs: None added

### Example 3: Runner on 1st leaves early, batter hits triple
- **Original:** R1
- **Hit:** Triple
- **Result:** R1 scores, batter to 3rd
- **Note:** Violation doesn't matter on triple/HR!

### Example 4: Hit value vs. actual bases (CRITICAL!)
- **Situation:** R2 leaves early, batter hits clean single to right, ball is overthrown and goes to fence
- **Without violation:** R2 would score, batter to 2nd on overthrow
- **Plate ump's call:** Single (that's what the batter earned)
- **With violation:** R2 stays at 2nd, batter to 1st
- **Why:** Hit value was SINGLE, ignore the overthrow
- **Key point:** Don't reward offense beyond the hit value!

### Example 5: One runner leaves, all runners affected
- **Situation:** R1 and R3, only R1 leaves early, batter hits clean double
- **Without violation:** R1 scores, R3 scores
- **With violation:** R1 to 3rd (not home), R3 scores
- **Why:** Even though only R1 left early, the rule affects ALL runners
- **Note:** R1 can't score on a double when violation occurs

---

**Print this and keep it in your pocket!** 📄

**Source:** Little League Baseball Official Regulations, Playing Rules, and Policies - Rule 7.13
