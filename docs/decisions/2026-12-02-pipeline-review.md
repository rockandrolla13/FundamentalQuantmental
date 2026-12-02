# Pipeline review: fix the arithmetic, add reading, then review

Date: 2026-12-02. Status: rules written in `docs/framework.md`. No code changed. Plan: `docs/plans/2026-12-02-pipeline-improvement.md`.

## Context
The memos of 2026-10-22 are poor. A design photo proposed three new stages after the gate: read the street, a counterparty review, and a synthesis that changes only on a missed fact or a wrong number. The question: do the new stages fix the memos?

What the sources say: the books put liquidity, documents and the price check before any call (Kricheff pp. 28, 138–142; Gatto pp. 59, 285, 369; Whitman pp. 71–72, 179). Research on language models says that code must compute the numbers (arXiv 2211.12588, 2311.09797). It also says that a critic of the same model adds little without an outside check (arXiv 2310.01798, 2402.08115).

What the data says: all eight memos break at least one invariant. For example, a cheap bond earns more in a recession than in a soft landing. The code faults are D1 to D8 in the plan.

## Options
1. **Add the three stages as drawn.** This is quick. But the reviewer receives numbers that are wrong by design, and the synthesis cannot fix a wrong model.
2. **Fix the engine only.** This gives correct numbers. But the judgement fields stay empty, so the memos still lack a thesis, a catalyst and a recovery.
3. **Fix the engine, add reading and a consistency gate, then add the review stages with a changed design.** This option takes the most work.

## Choice
Option 3. Reasons:
1. The invariants turn the worst faults into tests, and the tests need no market data.
2. Reading the documents fills the fields that the gate of F9 needs: catalyst, claims, recovery and invalidation.
3. The new design keeps the review stages from the photo. It changes two parts:
   - The reviewer uses a different model family or a different information set, and it has a recompute tool.
   - The synthesis may also change the view for a broken rule or an internal contradiction.

## Where the sources disagree
Gatto reads the documents late, as step 6, and Whitman reads them first. Both are right for their cases. Gatto writes about performing new issues, where the documents fine-tune the price. Whitman writes about distress, where the documents decide recovery. We decide by trigger: a sponsor owner, a runway under 8 quarters, or a price below 80 brings the documents forward (F14.2).

Blending the own view with the crowd lowers the average error (Halawi et al., arXiv 2402.18563). Independence keeps the own view informative (Lorenz et al. 2011). We keep both: we freeze the own view, report a blend beside it, and let Brier scores decide (F14.9).

## Tests that settle it
1. **Invariants (Phase 1).** I1 to I5 fail on today's code and pass after the fixes.
2. **Memo rubric.** A paired blind test of the old and new pipeline on the golden set (F13). The new pipeline must win more than half the pairs, and no outcome measure may fall.
3. **Calls.** The Brier score of the frozen PD beats the spread-implied PD by rating, after 12 months of calls.

## Our choices, with no source
1. 30 peer bonds as the minimum for a fair line (G11).
2. Two open judgement fields as the most a full memo may carry (I8).
3. Three kill criteria per memo (F14.10, stage 10).
4. An LME score of 3 or more triggers the LME case (F14.3).
