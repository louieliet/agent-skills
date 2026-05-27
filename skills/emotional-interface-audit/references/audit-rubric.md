# Emotional Interface Audit Rubric

Use this rubric when reviewing a concrete screen, component, or flow.

## Context

- What is the user trying to accomplish?
- What is the user's likely pressure level: exploratory, focused, rushed, anxious, blocked, or recovering from an error?
- What does the product need the user to feel in this moment?
- What evidence exists in the UI for that intended emotion?

## Target Emotions

Choose specific emotions. Avoid vague labels such as "good" or "nice".

Common positive target emotions:

- Clarity
- Confidence
- Safety
- Control
- Momentum
- Relief
- Curiosity
- Motivation
- Belonging
- Trust
- Pride

Common negative emotions to avoid unless intentionally useful:

- Confusion
- Anxiety
- Shame
- Distrust
- Frustration
- Helplessness
- Decision paralysis
- Uncertainty
- Impatience
- Cognitive overload

## Visceral Review

Ask:

- Does the first impression match the seriousness of the task?
- Is the hierarchy instantly scannable?
- Does color clarify state, risk, priority, or action?
- Are icons recognizable without relying on guesswork?
- Does the visual density feel calm, efficient, or overwhelming?
- Does motion help comprehension or merely add stimulation?
- Does the UI look credible enough for the user's stakes?

Watch for:

- Decorative polish that competes with the primary action
- Color used emotionally but not semantically
- Weak contrast in important states
- Too many equal-weight elements
- Visual inconsistency that lowers trust

## Behavioral Review

Ask:

- Is the next action obvious?
- Does the UI respond immediately after input?
- Are errors prevented before they happen?
- Are errors specific, humane, and recoverable?
- Can users understand what changed after an action?
- Is progress visible in multi-step flows?
- Are disabled, locked, loading, empty, and success states clear?
- Does the user keep a sense of control?

Watch for:

- Generic validation errors
- Dead-end empty states
- Missing loading feedback
- Ambiguous disabled buttons
- Hidden consequences
- Forced decisions before enough information is available
- Repeated user effort after a mistake

## Reflective Review

Ask:

- Does the experience communicate why the step matters?
- Does the product recognize user effort?
- Does progress feel meaningful?
- Does personalization feel helpful rather than invasive?
- Does the flow support the user's desired self-image?
- Would the user remember this as respectful, efficient, and trustworthy?

Watch for:

- Tasks that feel bureaucratic without purpose
- Lack of confirmation after meaningful effort
- Copy that sounds transactional when the moment needs care
- Personalization without user benefit
- Delight added where reassurance is needed

## Product-Emotion-Behavior Loop Template

Use this template for each major finding:

- Product element:
- Likely emotion:
- Likely behavior:
- Product response:

Example:

- Product element: A disabled "Continue" button with no explanation.
- Likely emotion: Uncertainty and mild frustration.
- Likely behavior: User scans the form repeatedly or abandons the step.
- Product response: Explain the missing requirement near the button and highlight incomplete fields inline.

## Priority Guidance

Prioritize findings in this order:

1. Trust and safety
2. Ability to complete the task
3. Error prevention and recovery
4. Decision clarity
5. Perceived progress
6. Motivation and emotional warmth
7. Delight and memorability

