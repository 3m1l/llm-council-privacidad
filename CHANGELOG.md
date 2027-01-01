# Changelog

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
