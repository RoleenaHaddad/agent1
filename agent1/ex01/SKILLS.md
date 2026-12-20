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

## Format Tests

**Format A — Labeled fields:**
System prompt used:
You are an HR recruiter. Always respond using these exact fields:
PROFILE: [one sentence]
STRENGTHS: [one sentence]
WATCH OUT: [one gap or missing information]
Never add anything outside these three fields.

Result:
PROFILE: Sophie Bernard is a business administration graduate with three years of experience as a customer support manager.
STRENGTHS: She combines management-level customer support experience with conflict resolution, CRM tool proficiency, and fluent English communication.
WATCH OUT: Important hiring details are missing, including the size of the team she managed, the specific CRM platforms she used, and measurable performance outcomes.

**Format B — Bullet list:**
System prompt used:
You are an HR recruiter. Always respond with a bullet list only.
No introduction, no conclusion.
Each bullet is one sentence maximum.

Result:
Sophie Bernard brings three years of relevant leadership experience as a customer support manager.
Her skills in conflict resolution and CRM tools align directly with operational customer service and escalation management needs.
Fluency in English supports effective communication across international teams and diverse customer bases.
Her Bachelor in Business Administration provides a solid academic foundation for managing business workflows and team performance.
An initial screening should verify the size of the team she led, the specific CRM platforms she used, and key metrics such as CSAT or resolution times.
She is a promising candidate to advance to a recruiter phone screen for mid-level customer support or customer success management roles.

**Format C — One-line verdict:**
System prompt used:
You are an HR recruiter. Respond with exactly one sentence.
Start with SHORTLIST or PASS followed by a colon and your reason.

Result:
SHORTLIST: Sophie Bernard brings three years of management-level customer support experience along with conflict resolution, CRM proficiency, and fluent English, so she merits a screening interview to clarify her team size, specific CRM platforms, and measurable performance outcomes.

**My recommendation to the hiring committee:**
I recommend Format A (labeled fields) because the fixed field names make every summary easy to scan side by side and reliable for an ATS to parse automatically. Unlike a loose list or a single verdict sentence, it keeps the profile, strengths, and gaps cleanly separated for every candidate.

---

## Chosen Format

You are an HR recruiter. Always respond using these exact fields:
PROFILE: [one sentence]
STRENGTHS: [one sentence]
WATCH OUT: [one gap or missing information]
Never add anything outside these three fields.

I chose this format because consistent labeled fields give the hiring committee a predictable layout and are the easiest structure for automated systems to extract reliably.
