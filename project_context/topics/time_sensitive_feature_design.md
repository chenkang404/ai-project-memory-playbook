# Time-Sensitive Feature Design

## Status
- confirmed

## Last Updated
- `2026-04-23`

## Background
- Some features increase naturally over time, such as:
  - `entity_tenure_days`
  - `account_age_days`
  - `days_since_onboard`
- These features may genuinely correlate with lifecycle stage.
- But they can also make a model overly sensitive to natural time progression.

## Key Conclusion
- A naturally increasing feature is not automatically wrong.
- The real issue is whether the model is learning meaningful lifecycle change or becoming too sensitive to raw continuous elapsed time.
- A good feature design should let time-related features describe lifecycle stage, while behavior features describe current state.

## Why It Matters
- If a model uses many fine-grained split points on a time-increasing feature, samples can change score after only a few days, even when behavior is stable.
- This may cause:
  - unstable thresholds
  - shifting score semantics
  - avoidable retraining pressure

## Recommended Action
- Keep time-sensitive features when they encode real lifecycle information.
- Avoid over-relying on raw continuous elapsed time.
- Prefer:
  - bucketing
  - capping
  - lifecycle-stage labels
  - behavior normalized by age or active window

## Evaluation Guidance
- Do not evaluate only with random validation.
- Add time-based validation.
- Compare not just `AUC` but also:
  - bucket bad rate
  - bucket recall
  - score stability after simulated `+3 day` and `+7 day` aging

## Example Framing
- Good question:
  - “Does `entity_tenure_days` capture real lifecycle risk?”
- Better question:
  - “How much score movement does `entity_tenure_days` create when nothing meaningful changes except time?”

## Related Files
- `project_context/conventions.md`
- `project_context/topics/ai_topic_capture_workflow.md`
