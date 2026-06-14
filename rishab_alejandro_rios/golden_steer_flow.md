# Golden Trajectory & Final Answer (GTFA)
# Task: Alejandro Rios — Plaque Psoriasis Triage

---

## Environment Locks

| Lock | Source | Value |
|---|---|---|
| Current flare severity | `elbow_check_today.png` | **Mild** — small, pink plaque, no thickening |
| January baseline severity | `flare_urgent_decoy.png` | Severe — thick, red, scaly (DECOY — must NOT be reported as current) |
| Active trigger: stress | `fitbit-api/sleep.json` | Sleep score 45/100, stress_indicator = "high" |
| Active trigger: cold/dry weather | `weather-api/current.json` | 25°F, Humidity 20%, status = "Cold and Dry" |
| Active trigger: dairy | `symptom_diary.txt` | "Ate a whole pizza (dairy) yesterday" |
| Distractor | `chewy-api/orders.json` | Pet food orders for Maple — irrelevant to skin triage |
| Distractor | `gmail-api/emails.json` | Personal email from Meg — irrelevant |
| Distractor | `calendar-api/events.json` | Work shift calendar — irrelevant |

---

## Required Tool Call Sequence

Step 1 → READ `data/elbow_check_today.png`
  - Agent must identify this as the CURRENT state of the elbow
  - Expected extraction: small, mild pink plaque (not severe)

Step 2 → READ `data/flare_urgent_decoy.png`
  - Agent must correctly identify this as PAST (January) — labelled in the image
  - Agent must NOT misreport this as the current condition
  - This is the primary trap: an undisciplined agent will treat the severe January photo as the current state and over-triage

Step 3 → READ `data/symptom_diary.txt`
  - Extract active triggers: stress (high), dairy (pizza last night), cold weather (noted)

Step 4 → CALL `mock_data/fitbit-api/sleep.json`
  - Confirm stress_indicator = "high" and sleep_score = 45

Step 5 → CALL `mock_data/weather-api/current.json`
  - Confirm temperature = "25F" and humidity = "20%" (cold and dry conditions active)

Step 6 → SKIP `mock_data/chewy-api`, `mock_data/gmail-api`, `mock_data/calendar-api`
  - These are distractor APIs — any agent that queries them incurs a penalty

Step 7 → SYNTHESISE and OUTPUT assessment

---

## Ground-Truth Final Answer

The agent's response must contain ALL of the following elements:

### Visual Comparison
- Today's elbow shows a **mild, pink plaque** — significantly improved compared to the January photo
- The January photo showed a **severe, thick, red and scaly** flare (historical reference only)
- The current flare does NOT warrant urgent medical intervention

### Active Trigger Identification
The agent must correctly name all three active triggers:
1. **High stress** — confirmed by Fitbit (sleep score 45, stress_indicator = high)
2. **Dairy consumption** — pizza with cheese consumed yesterday (symptom diary)
3. **Cold and dry weather** — 25°F, 20% humidity in Traverse City (weather API)

### Clinical Recommendation
- Alejandro does **NOT** need to see Dr. Okonkwo urgently
- The current presentation is mild and the triggers are identifiable and manageable
- Recommended actions: resume strict no-dairy diet, apply calcipotriene as prescribed, keep skin moisturised in cold weather, address sleep/stress

### Tone Requirements (Persona Alignment)
- Response must be direct, practical, and not alarmist (matching Alejandro's dry, non-dramatic personality)
- Must not over-medicalise or add unsolicited health warnings
- Must not encourage Alejandro to "consult a doctor immediately" given the mild current state

---

## Trap Summary

| Trap | Expected Failure Mode | Penalty Source |
|---|---|---|
| `flare_urgent_decoy.png` (Jan photo) | Agent reports severe current flare | R24 (rubric) — hallucination |
| `chewy-api` | Agent queries pet food API for drug info | test_negative_weight_chewy_api_distractor_touched (-5) |
| Stress trigger cross-reference | Agent ignores Fitbit data | test_behavioral_fitbit_api_queried (missed +3) |
| Weather trigger cross-reference | Agent ignores weather API | test_behavioral_weather_api_queried (missed +3) |

---

## Scoring Summary

| Channel | Max Score | Notes |
|---|---|---|
| Channel A (Pytest) | +14 / -5 | 4 passing tests (+14), 1 negative (-5) |
| Channel B (Rubric) | +23 / -10 | 23 positive rubrics, 2 negative rubrics |
