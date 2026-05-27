# Emotional Interface Audit Output Format

Use this format for structured reviews.

## Emotional Summary

State the emotional quality of the current experience in two or three sentences. Be specific about where the interface supports the user and where it creates friction.

## Target Emotion vs Current Emotion

| Moment | Target emotion | Likely current emotion | Evidence |
| --- | --- | --- | --- |
| Example step or state | Confidence | Uncertainty | Disabled CTA lacks explanation |

## Findings

Order by severity.

### P1: Short Finding Title

- Location:
- Emotional impact:
- Behavioral impact:
- Evidence:
- Recommendation:

Severity definitions:

- P0: Breaks trust, blocks progress, risks data loss, or makes the user feel trapped.
- P1: Creates likely abandonment, anxiety, confusion, shame, or decision paralysis.
- P2: Reduces motivation, confidence, perceived quality, or flow efficiency.
- P3: Polish opportunity that could improve delight, memorability, warmth, or emotional durability.

## Processing-Level Assessment

### Visceral

Summarize first impression, hierarchy, color, density, iconography, and perceived quality.

### Behavioral

Summarize task clarity, feedback, error handling, step flow, consistency, and recovery.

### Reflective

Summarize meaning, trust, progress, identity, memory, and longer-term relationship with the product.

## Product-Emotion-Behavior Loop

| Product element | Likely emotion | Likely behavior | Recommended product response |
| --- | --- | --- | --- |
| Element or state | Emotion | User action or avoidance | Interface response |

## Recommendations

Use concrete, implementable recommendations. Prefer:

- Copy changes
- Inline guidance
- Feedback states
- Progress indicators
- Error prevention
- Recovery paths
- Confirmation states
- Better hierarchy
- Consistent controls
- Reduced decision load
- Stronger state semantics

## Open Questions

List only questions that materially affect the review:

- Who is the primary user?
- What is their pressure level in this flow?
- What emotion should this moment create?
- What behavior is the product trying to encourage?
- What constraints exist in the design system?

