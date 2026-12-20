# SKILLS.md — HR Recruiter

## System Prompt Observations

**Test A result (everything in one message):**
**Candidate Summary – Alice Martin**

Alice Martin is a marketing professional with **5 years of experience** in the field. She has expertise in SEO, copywriting, and project management, combining content creation and digital marketing skills with the ability to coordinate and manage projects.

**Key Skills:**

- Search Engine Optimization (SEO)
- Copywriting and content creation
- Project management

**Overall Assessment:** Alice appears to be a well-rounded marketing candidate with a combination of digital marketing, writing, and organizational skills.

**Test B result (with system prompt):**
Candidate: Alice Martin. Experience: 5 years in marketing. Core skills: SEO, copywriting, and project management.

**Why the system prompt approach is more reliable:**
Putting the role, plain-text constraint, and length limit in the system prompt stopped the model from inventing headings, bullet lists, and commentary. Repeating the same user message produced the exact same structure, which is essential when processing dozens of CVs consistently[cite: 9, 12, 13].

---

## Chosen Approach

Separating the fixed ATS rules into a system prompt and sending only the candidate data as the user prompt enforces a predictable output across repeated runs. This keeps summaries compact and consistent enough for hiring committees and automated screening[cite: 9, 12, 13].
