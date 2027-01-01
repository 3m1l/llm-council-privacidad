# Changelog

## 2.0.1

- Trigger phrases in Spanish added to the description.
- If sub-agents are not available, the skill says so and runs the advisors one at a time.
- Checklist before presenting: every advisor has both closing lines, the Outsider gets only the decision, and the verdict has all seven sections.
- Note: the 2.0.1 prompt changes do not by themselves prevent the Outsider from receiving context; that was seen in testing.

## 2.0.0

- Outsider advisor receives only the decision statement, without file context or personal details.
- Each advisor states its key assumption and what fact would change its mind.
- Quick mode (default, 7 calls, one reviewer) and Full mode (11 calls, five reviewers).
- If the user states a preferred option, the Contrarian argues against it first.
- Missing numbers are written as "unknown" and listed in the verdict; they are not invented.
- Verdict adds "Missing Data" and "How to Check in 2 to 4 Weeks" sections.
- Claims in the verdict are tagged [SEGURO], [PROBABLE] or [SUPOSICIÓN].
- Responds in the user's language.
- Test cases for trigger and non-trigger phrases.

## 1.0.0

- Privacy and security rules added to the original skill by Ole Lehmann.
- Context reading limited to explicit files; sensitive-file list; redaction before sending.
- Sub-agents do not read files or use tools.
- Verdict delivered in chat only; transcripts off by default.
