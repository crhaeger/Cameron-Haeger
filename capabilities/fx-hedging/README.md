# FX Hedging

This capability analyzes foreign exchange exposure and compares forward contracts, money-market hedges, currency options, and unhedged positions.

## Project

**Scenario:** Transmission-Parts

**Engagement:** Scenario 11 — Transmission-Parts

**Exposure:** EUR 12,000,000 receivable in 91 days.

**Project Status:** Stages 1–5 completed.

## Project Deliverables

### Stage 2 — Model Specification
- [FX Hedging Specification](spec.md) — Model requirements, assumptions, formulas, and calculation methodology.

### Stage 3 — Excel Model
- [Excel Hedging Model](model.xlsx) — Financial calculations, hedge comparisons, and exchange-rate sensitivity analysis.
- [Build Audit](../../analysis/2026-11-11-transmission-parts-build-audit-analysis.md) — Formula integrity and model compliance verification.

### Stage 4 — Market Data and Model Verification
- [Market-Data Memo](../../data/2026-11-15-transmission-parts-market-data-memo.md) — Market inputs, benchmark interest rates, assumptions, and model verification.
- [Market-Data Analysis](../../analysis/2026-11-15-transmission-parts-stage4-market-data-analysis.md) — Market-data verification and FX Hedging Lab cross-check.

### Stage 5 — Independent Validation and Final Decision
- [Independent Muse Output](../../analysis/2026-11-18-transmission-parts-muse-independent-output.md) — Original independent AI hedge calculations.
- [Validation Analysis](../../analysis/2026-11-18-transmission-parts-validation-analysis.md) — Excel comparison, hand calculations, discrepancy classification, and specification retrospective.
- [CFO Decision Memo](../../docs/decisions/2026-11-18-transmission-parts-hedge-decision-memo.md) — Final hedging recommendation and executive justification.

## Final Recommendation

The forward hedge is the preferred strategy for the EUR 12 million receivable because it provides cash-flow certainty, operational simplicity, and avoids additional borrowing or an upfront option premium.

Under the assigned scenario, the forward contract provides fixed USD proceeds of $13,983,600. Even if the bank requotes near the covered-interest-parity-implied rate of 1.1095 USD/EUR, the forward remains the preferred strategy under the modeled assumptions.

The executable forward quote and transaction costs must be verified before execution.

## Additional Documentation

- [Main Portfolio README](../../README.md)
- [AI Prompt Log](../../prompt-log.md)
