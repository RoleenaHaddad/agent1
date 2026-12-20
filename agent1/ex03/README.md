## Format Robustness

**Which candidate broke my format:**
Candidate 3 (`unknown`) was the edge case that would break a naive prompt because all fields were marked `unknown` with no usable background or skills.

**How I handled the incomplete profile:**
I added explicit fallback rules to `SYSTEM_PROMPT_LABELED` instructing the model to output `Insufficient data` for missing fields and `PASS: Incomplete profile; no further data available.` instead of inventing facts.

**How I adapted for the prose version:**
I replaced field labels, colons, and bullet lists with a strict plain-prose rule summarizing the same facts in 2 to 3 sentences, and added a one-sentence fallback when no candidate details are available.
