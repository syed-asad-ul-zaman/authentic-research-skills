---
name: research-verification-audit
description: Audit and verify gathered research, data, citations, statistics, and media to confirm factual accuracy, check for bias or manipulation, and ensure the findings genuinely satisfy the original research objective. Use whenever the user wants to fact-check research, verify data or AI-generated citations, audit claims against a goal, or validate whether collected information is trustworthy and complete.
---

# Research Verification Audit

Verify gathered research across two gates: (1) Objective Fit (does this actually answer what was asked?) and (2) Factual, Statistical, and Source Integrity (is it true, unbiased, and traceable?).

## When to Use

- User asks to verify, fact-check, or audit collected research, notes, or AI-generated findings
- User wants to check if gathered data satisfies a specific research goal, brief, or hypothesis
- User needs to spot fake citations, misleading statistics, cherry-picked data, or weak sources

## Gate 1: Objective Satisfaction and Coverage Audit

Before checking individual facts, test whether the gathered research actually solves the user's purpose:

1. **Goal Alignment Check:** Compare every section of the findings against the original research question/objective. Flag any tangential filler that does not serve the decision or question.
2. **Completeness & Blind-Spot Check:** Identify missing variables, counter-arguments, timeframes, or edge cases needed for a balanced answer.
3. **Actionability Verdict:** Rate the gathered package as **Satisfied** (answers the core question with sufficient evidence), **Partially Satisfied** (core answered, specific gaps listed), or **Not Satisfied** (off-target or unsupported).

## Gate 2: Five-Layer Verification Parameters

Audit the gathered evidence against these five parameter layers:

### 1. Source Credibility & Governance (CRAAP + Transparency)

- **Currency:** Is the data current enough for the topic's rate of change?
- **Relevance:** Does the source address the exact population, market, or context of the research?
- **Authority:** Does the author/institution have verifiable domain expertise?
- **Accuracy:** Are claims backed by cited primary evidence rather than anonymous assertions?
- **Purpose & Bias:** Are funding sources, sponsors, or conflicts of interest disclosed?

### 2. Evidence Strength & Reproducibility

- Check where each claim sits on the evidence hierarchy (Systematic Review/Meta-Analysis > Randomized Controlled Trial > Observational/Cohort > Case Report/Expert Opinion).
- Verify sample size, methodology transparency, and whether independent replications support the finding. Do not treat a single small or unblinded study as settled proof.

### 3. Citation & Primary-Record Verification (Anti-Hallucination Check)

Treat every citation, quote, and statistic—especially from AI tools—as unverified until it passes three checks:

1. **Existence:** Confirm the URL, DOI, PMID, or document exists in an authoritative index.
2. **Metadata Match:** Confirm title, author names, publication venue, and year match the actual record.
3. **Passage Support:** Open the full text and verify that the cited passage or table actually says what the research claims, in its original context.

### 4. Statistical, Logical, and Visual Integrity

Scan the data and charts for manipulation:

- **Cherry-Picking & P-Hacking:** Check for selective date ranges, excluded outliers without justification, or claims built on borderline significance without effect sizes.
- **Logical Fallacies:** Check for correlation confused with causation, survivorship bias (analyzing only winners/survivors while ignoring dropouts), and Simpson's paradox (group trends reversing when split into subgroups).
- **Chart Hygiene (SCAM):** Verify **S**ource clarity, **C**hart type suitability, **A**xes integrity (zero baseline on bar charts, no inverted axes, consistent intervals), and **M**essage alignment with the underlying numbers.

### 5. Digital Media & Provenance Check

For images, videos, screenshots, or social posts:

- Verify **Provenance** (original file vs repost), **Source** (uploader identity), **Date** (original capture time via metadata/archives), and **Location** (visual landmarks/geolocation match).

## Verification Report Output Format

Present the audit clearly using this structure:

1. **Objective Satisfaction Verdict:** Satisfied / Partially Satisfied / Not Satisfied + 2-sentence explanation.
2. **Verified Findings:** Claims that passed all checks, paired with their primary source.
3. **Flagged Issues (Red/Yellow):** Specific claims with missing primary sources, outdated dates, bias, broken citations, or goal mismatch, plus how to fix each one.
4. **Remaining Gaps:** What specific evidence is still needed to fully satisfy the original goal.

## Gotchas

- **Trusting Working Links Without Reading Content:** A real DOI or live URL can still be cited to support a claim the paper actually contradicts. Always verify passage-level meaning.
- **Mistaking Volume of Sources for Quality:** Ten blogs repeating the same unverified statistic equal one weak source, not ten confirmations. Trace back to the single origin.
