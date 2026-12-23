# Healthcare & Zero-PHI Localization Rules

Practical Cursor rules distilled from [Health Vietnam](https://github.com/healthvietnam/healthvietnam.com) ([`.cursor/rules/health-vietnam-reference.mdc`](https://github.com/healthvietnam/healthvietnam.com/blob/main/.cursor/rules/health-vietnam-reference.mdc)) for clinical calculators, health reference hubs, and multilingual patient education apps.

## Zero-PHI & Privacy Boundaries

- Never transmit lab values, symptom descriptions, ages, weights, medications, CVs, or sensitive health inputs to analytics platforms, ad pixels, or third-party trackers.
- Run clinical scoring and screener calculations client-side (browser-private) or through stateless, read-only tool calls without persisting user inputs.
- Gate advertising or marketing scripts strictly away from sensitive condition and symptom reference pages.

## Clinical Accuracy & Attribution

- Cite the exact clinical standard and guideline edition per calculator rather than applying a single regional rule globally (for example, WHO Asia-Pacific BMI/TDEE cutoffs vs. CKD-EPI 2021 eGFR or AHA PREVENT 2024).
- Delegate numerical clinical scoring to deterministic calculators or validated MCP tool calls (`calculate_health_metric`) rather than LLM mental arithmetic.
- Display clear educational-only disclaimers and urgent red-flag care guidance where appropriate; never present reference tools as diagnostic or prescribing systems.

## Multilingual & UI Consistency

- Keep regional clinical cutoffs, localized nutrition databases, and unit conversions (`SI` vs. `US` conventional units) explicit when translating across languages.
- Use crisp inline SVG icons instead of ambiguous raw Unicode arrows for interactive UI controls, reserving Unicode arrows only for inline mathematical or unit-conversion prose (for example, `HbA1c -> eAG`).
