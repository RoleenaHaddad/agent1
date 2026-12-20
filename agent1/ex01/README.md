# Exercise 01 — Format as a Constraint

## Format Tests

**Profile used for all 3 tests:**
Name: Sophie Bernard
Experience: 3 years as customer support manager
Skills: conflict resolution, CRM tools, English (fluent)
Education: Bachelor in Business Administration

### Format A — Labeled fields (ATS-friendly)
**System prompt:**
You are an HR recruiter. Always respond using these exact fields:
PROFILE: [one sentence]
STRENGTHS: [one sentence]
WATCH OUT: [one gap or missing information]
Never add anything outside these three fields.

**Result:**
PROFILE: Sophie Bernard is a business administration graduate with three years of experience as a customer support manager.
STRENGTHS: She combines management-level customer support experience with conflict resolution, CRM tool proficiency, and fluent English communication.
WATCH OUT: Important hiring details are missing, including the size of the team she managed, the specific CRM platforms she used, and measurable performance outcomes.

### Format B — Bullet list
**System prompt:**
You are an HR recruiter. Always respond with a bullet list only.
No introduction, no conclusion.
Each bullet is one sentence maximum.

**Result:**
Sophie Bernard brings three years of relevant leadership experience as a customer support manager.
Her skills in conflict resolution and CRM tools align directly with operational customer service and escalation management needs.
Fluency in English supports effective communication across international teams and diverse customer bases.
Her Bachelor in Business Administration provides a solid academic foundation for managing business workflows and team performance.
An initial screening should verify the size of the team she led, the specific CRM platforms she used, and key metrics such as CSAT or resolution times.
She is a promising candidate to advance to a recruiter phone screen for mid-level customer support or customer success management roles.

### Format C — One-line verdict
**System prompt:**
You are an HR recruiter. Respond with exactly one sentence.
Start with SHORTLIST or PASS followed by a colon and your reason.

**Result:**
SHORTLIST: Sophie Bernard brings three years of management-level customer support experience along with conflict resolution, CRM proficiency, and fluent English, so she merits a screening interview to clarify her team size, specific CRM platforms, and measurable performance outcomes.

### Recommendation to the hiring committee
I recommend Format A (labeled fields) because the fixed field names make every summary easy to scan side by side and reliable for an ATS to parse automatically. Unlike a loose list or a single verdict sentence, it keeps the profile, strengths, and gaps cleanly separated for every candidate.
