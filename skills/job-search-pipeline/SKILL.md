---
name: job-search-pipeline
description: Run an evidence-based job search from candidate profiling through current-opening discovery, job-description analysis, CV improvement and tailoring, application tracking, and interview preparation. Use for any job-search, career-fit, CV, JD-alignment, application, or interview task; load only the phase references needed for the request while preserving one verified source of truth.
---

# Job Search Pipeline

Use this skill as the single entry point. Select only the relevant phase references; do not execute the entire pipeline for every request.

## Route the request

- Build or refresh background evidence: read [candidate-profile.md](references/candidate-profile.md).
- Find suitable current openings: read [job-discovery.md](references/job-discovery.md).
- Evaluate a JD or decide whether to apply: read [jd-alignment.md](references/jd-alignment.md).
- Audit, improve, or tailor a CV: read [cv-improvement.md](references/cv-improvement.md).
- Organize applications and handoffs: read [application-pipeline.md](references/application-pipeline.md).
- Prepare for interviews or CV deep dives: read [interview-preparation.md](references/interview-preparation.md).

Read multiple references when a request crosses phases. For an end-to-end search, use this sequence:

1. Build the verified candidate profile.
2. Discover and screen current openings.
3. Map a shortlisted JD to candidate evidence.
4. Tailor the CV using the gap map.
5. Recheck the final CV against the JD.
6. Record the exact submitted artifacts.
7. Prepare interviews from the submitted CV and JD.

## Global controls

- Distinguish `verified`, `candidate-stated`, and `inferred` information.
- Never invent skills, metrics, responsibilities, publications, methods, or outcomes.
- Preserve a master profile and master CV; create separate opportunity-specific versions.
- Require live verification and source links for current openings.
- Require user approval before submitting an application or sending an external message.
- Surface mandatory constraints and contradictions early.
