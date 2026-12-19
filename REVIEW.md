# Review methods and roadmap

[Open the showcase](README.md) · [Facilitator guide](EDUCATORS.md)

**Independent clinical validation and learning-outcome studies are pending.** These fictional exercises are for education only.

## What we check

| Question | Method | Limit |
| --- | --- | --- |
| Can a case be reproduced? | Replay a fixed case and seed against a recorded build. Compare event timing and task ownership. | A repeatable case can still be physiologically implausible. |
| Can the chart give away a future finding? | Compare the evidence available before and after a stage change. Check that opening a role view does not advance time. | Reviewers still need to look for indirect clues in wording and artwork. |
| Can the tests catch handoff errors? | Deliberately change a known case, such as marking interrupted delivery complete or tentative housing confirmed. Check whether the regression suite detects the change. | This tests the software. Learners must be observed separately. |
| Can a prior visit change the current chart? | Trace patient identity and encounter history, then check what the learner explicitly reconciled. | Historical data may be incomplete even when the link is correct. |

## How to review a case

Choose a discipline and one fictional scenario. Record the build, exercise ID, simulation time and seed if available. Review the opening data, the timing of new information, plausible alternative actions and the debrief. Flag any point where the simulation rewards an assumption.

For a clinical concern, describe the exact cue, explain why it matters and link the relevant public reference when available. Separate a software defect from a disputed clinical assumption. Flag unresolved disagreements for a second reviewer. Recheck any correction against the same case and a contrasting case.

## Planned work

1. **Clinical review.** Ask reviewers in respiratory therapy, nursing and social work to independently examine the three handoffs, including timing and credible alternatives.
2. **Classroom observation.** Observe first-time users, compare ratings between facilitators and record where prompts or navigation influenced the result.
3. **Transfer of learning.** Try a different case later to see whether the learner carries the reasoning forward.
4. **Multi-patient shift.** Prototype competing priorities, interruptions and an end-of-shift reconstruction after the single-patient workflows are reliable.

[Suggest a review or collaboration](https://github.com/Swixixle/ascend-again-health/issues/new/choose). GitHub issues are public. Share only fictional examples.
