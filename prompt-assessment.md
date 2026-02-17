# Prompt Architect Assessment

## Prompt Under Review

**Title:** Executive Workback Plan for Apple's Developer Community Recognition Initiative (Cohort Model)
**Target Model:** Claude (DETAIL Mode)
**Assessed:** 2026-02-17

---

## Overall Rating: 8.2 / 10 — Strong, with targeted improvements available

This is a well-constructed, high-specificity prompt that demonstrates advanced prompt engineering instincts. It would produce strong output from most frontier models. The assessment below identifies what works, what could break, and what to tighten.

---

## 1. STRUCTURAL ANALYSIS

### Strengths

- **Clear role assignment.** The persona ("senior Big Tech program director and executive PMO lead") is specific enough to anchor tone and domain vocabulary without over-constraining the model.
- **Explicit audience definition.** Naming the reviewers (Cat, Esther, Susan, Joz) and their roles gives the model a concrete frame for calibrating formality, detail level, and political sensitivity.
- **Section-by-section output spec.** Requiring 8 distinct numbered sections with sub-bullets prevents the model from merging or omitting deliverables. This is one of the strongest aspects of the prompt.
- **Phased structure with consistent schema.** Each phase requiring deliverables, RACI owner, dependencies, hard gates, and escalation triggers creates a repeatable contract the model can follow.
- **Constraints block at the end.** Explicit prohibitions ("no vague language," "no TBD placeholders," "be conservative on capacity") act as guardrails that reduce drift.
- **Tone instruction is precise.** "This is not a community brainstorm. This is executive risk containment." — This single line does more work than a paragraph of tone guidance. Effective.

### Structural Issues

| Issue | Severity | Detail |
|-------|----------|--------|
| No explicit output format | Medium | The prompt asks for 8 sections but doesn't specify format (markdown, document outline, slide-ready bullets, narrative prose). The model will guess. If this is going into a Google Doc vs. a Keynote vs. a Notion page, the formatting will differ significantly. |
| Section length guidance is sparse | Medium | Only Section 1 has a length constraint ("1 page"). Sections 5–8 could balloon or compress unpredictably. |
| No word/token budget | Low | For a prompt this long generating this much output, there's risk of truncation in models with shorter output windows. No instruction to prioritize if space runs out. |

---

## 2. ROLE & PERSONA CALIBRATION

**Current persona:** "senior Big Tech program director and executive PMO lead responsible for de-risking high-visibility, SVP-reviewed initiatives."

**Assessment:** This works well. It activates the right register — structured, risk-aware, politically savvy. Two refinements:

1. **"Big Tech" is generic.** Since the context is explicitly Apple, the persona could be tightened to "senior Apple program director" or "senior program director operating within Apple's executive review culture." This would better activate Apple-specific norms (e.g., keynote culture, Newsroom conventions, SVP review dynamics).

2. **The persona doesn't specify POV relationship to the named people.** The prompt says Ricardo is the program owner, but it's ambiguous whether the model is writing *as* Ricardo, *for* Ricardo, or *advising* Ricardo. This matters because it changes voice. Recommendation: add "You are writing as Ricardo, the program owner" or "You are advising Ricardo" explicitly.

---

## 3. CONTEXT COMPLETENESS

The "Context Inputs" section is well-organized into four blocks (Launch Strategy, Executive Posture, Structural Guardrails, Roles). Assessment by block:

| Block | Completeness | Gap |
|-------|-------------|-----|
| Launch Strategy | High | Missing: budget range, agency involvement status, whether any creative assets exist yet |
| Executive Posture | High | Strong political framing. Missing: what specifically triggered the "conditional yellow" — model can't fully address Joz's concerns without knowing the exact objection |
| Structural Guardrails | High | Clean and actionable. No gaps. |
| Roles | Medium | Missing: team size under Cat, whether Ricardo has direct reports, agency/vendor involvement, who specifically is PR/Legal/Brand (named contacts vs. functions) |

**Key gap:** The prompt references "political learnings from the recent Joz review" but doesn't explicitly state what those learnings are beyond fragments. The model will infer, but inference introduces risk. A 2–3 sentence summary of "what went wrong in the Joz review" would significantly improve output fidelity.

---

## 4. INSTRUCTION CLARITY & AMBIGUITY RISKS

### Ambiguous Instructions

1. **"Build the following sections in order. Do not merge sections."**
   - "In order" could mean: output them sequentially, or build each one considering the prior ones. Both are probably intended, but the model could interpret this as "don't cross-reference between sections," which would weaken the plan.
   - **Fix:** "Build the following sections sequentially. Each section should be self-contained but may reference prior sections. Do not merge or combine sections."

2. **"3–5 year growth narrative (25 -> 35 -> 50 with alumni layer)"**
   - This is stated as a fact, but it's unclear whether the model should *justify* this trajectory or *assume and present* it. If Joz was skeptical, the model needs to know: defend this number, or just state it?
   - **Fix:** Add "Justify this growth trajectory with a defensible rationale" or "Present this trajectory as decided; do not re-litigate the numbers."

3. **"Be realistic, not optimistic" (Risk Register)**
   - Good instinct, but "realistic" is subjective. The model has no ground-truth data on Apple's internal capacity, political dynamics, or Cat's actual ramp speed.
   - **Fix:** Add "Assume moderate-to-high probability for risks that depend on cross-functional alignment or executive availability."

4. **"Background checks if required"**
   - "If required" is a TBD in disguise. The prompt bans TBDs but contains one. Either make this a hard gate or remove the conditional.

### Clear Instructions (Well Done)

- "No nomination model in Year 1" — unambiguous scope boundary
- "Single spokesperson in executive settings" — actionable guardrail
- "Cohort size must be locked at 25" — hard constraint, no wiggle room
- "Reintroduce 1M+ aggregate reach data point" — specific, traceable

---

## 5. OUTPUT QUALITY RISKS

### Risk: Hallucinated Specifics
The prompt asks for weekly sprint views, specific dates, and RACI assignments. The model doesn't know actual team calendars, procurement timelines, or Apple's internal review cadences. It will generate plausible but fictional specifics.

**Mitigation:** Add a framing line: "Where specific dates or internal processes are unknown, use placeholder markers like [DATE TBD] or [CONFIRM WITH: team] rather than fabricating specifics." This contradicts the "no TBD" constraint, so you need to decide which is more important: completeness or accuracy.

### Risk: Tone Inconsistency Across 8 Sections
The tone instruction appears once at the end. Over 8 long sections, the model may drift toward a more casual or generic consulting tone, especially in later sections (Risk Register, Failure Modes).

**Mitigation:** Reinforce tone at section transitions, or add: "Maintain executive-grade tone throughout all sections. Do not shift to casual or workshop-style language in any section."

### Risk: RACI Table May Conflict with Prose
If the RACI table in Section 6 assigns ownership differently than the per-phase RACI in Section 3, the output will be internally inconsistent.

**Mitigation:** Add: "The RACI table in Section 6 must be consistent with ownership assignments in the Phased Workback Plan (Section 3)."

---

## 6. PROMPT ENGINEERING PATTERNS — WHAT'S USED AND WHAT'S MISSING

| Pattern | Present? | Notes |
|---------|----------|-------|
| Role/persona assignment | Yes | Strong |
| Audience specification | Yes | Strong |
| Structured output format | Yes | Strong — 8 sections with sub-requirements |
| Few-shot examples | No | Could help for the Risk Register or RACI table format |
| Chain-of-thought instruction | No | Not needed for this task type |
| Negative constraints ("do not") | Yes | Good use — "do not merge sections," "no vague language" |
| Prioritization instruction | No | Missing — if the model must choose between depth and breadth, no guidance exists |
| Output length guidance | Partial | Only Section 1 has "1 page" |
| Verification/self-check instruction | No | Adding "After completing all sections, verify internal consistency across RACI assignments, dates, and owner references" would improve quality |
| Iterative refinement hooks | No | No instruction for the model to flag areas of uncertainty or request clarification |

---

## 7. RECOMMENDED REVISIONS

### High Priority

1. **Specify the output format explicitly.**
   Add at the top: "Output as a structured document using markdown headers (##) for each section, bullet points for deliverables, and tables for RACI and Risk Register."

2. **Clarify the author's voice.**
   Add: "You are writing this plan as Ricardo, the program owner, for review by the named stakeholders."

3. **Add a consistency check instruction.**
   Add at the end before Constraints: "After generating all sections, cross-check that RACI assignments, dates, and ownership references are internally consistent."

4. **Provide the Joz review context explicitly.**
   Add 2–3 sentences summarizing what specifically went wrong or was challenged in the Joz review so the model can directly address those concerns.

### Medium Priority

5. **Add section length guidance for Sections 2–8.**
   Example: "Sections 2–4: 2–3 pages each. Sections 5–8: 1–2 pages each."

6. **Resolve the TBD contradiction.**
   Either allow structured placeholders (e.g., "[CONFIRM: date]") or remove conditional language like "if required" from the phase descriptions.

7. **Add a prioritization instruction.**
   "If output length becomes a constraint, prioritize Sections 1–4 (strategic and operational) over Sections 5–8 (supporting artifacts)."

### Low Priority

8. **Add one example row for the Risk Register.**
   Providing a single example row (risk, probability, impact, mitigation, owner) would anchor the model's format choices.

9. **Consider a "Reader's Guide" section.**
   For a document this complex, a brief section at the top explaining how to read and navigate the plan would improve usability for Cat, who is still ramping.

---

## 8. SECURITY & SENSITIVITY NOTES

- The prompt contains real names (Ricardo, Cat, Esther, Joz, Susan), Apple-specific program details, and internal political dynamics. If this prompt is used with any model that trains on inputs or logs prompts, this constitutes a data exposure risk.
- The "Failure Modes" section could generate content that, if leaked, would be embarrassing to the program or individuals. Consider whether that section should be generated separately with stricter access controls.
- No PII beyond first names, but combined with program details, individuals may be identifiable.

---

## 9. SUMMARY VERDICT

| Dimension | Score | Notes |
|-----------|-------|-------|
| Clarity | 8/10 | A few ambiguities (voice, format, conditional language) |
| Completeness | 8/10 | Missing Joz review specifics, team sizing, budget context |
| Structure | 9/10 | Excellent section breakdown with consistent sub-requirements |
| Constraint Design | 8/10 | Strong negative constraints; one internal contradiction (TBD ban vs. conditional language) |
| Tone Calibration | 9/10 | The closing tone instruction is one of the best I've seen |
| Output Predictability | 7/10 | Format unspecified; length uncontrolled for most sections; hallucination risk on dates/specifics |
| Reusability | 6/10 | Highly specific to this initiative — not templatable without significant rework |
| **Overall** | **8.2/10** | **Production-quality prompt with targeted improvements available** |

This prompt will produce strong output as-is. The recommended revisions would move it from "strong" to "bulletproof."
