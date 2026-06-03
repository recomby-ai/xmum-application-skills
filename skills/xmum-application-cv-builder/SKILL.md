---
name: xmum-application-cv-builder
description: "Use when drafting, rewriting, auditing, or tailoring a general English CV/resume for graduate applications, research master's, MPhil, PhD, internships, jobs, scholarships, or application-adjacent opportunities; defaults to a clean no-photo, no-pronoun, evidence-based international CV/resume."
---

# XMUM Application CV Builder

## Purpose

Use this skill to create or improve a general English CV or resume for applications. The default is a clean international CV/resume suitable for graduate school, research programs, internships, jobs, scholarships, and application-adjacent opportunities unless the target institution or employer gives different instructions.

This skill borrows the useful logic of resume/CV workflows: section strategy, target tailoring, action-verb bullets, truthful quantification, and simple readable formatting. It is not a decorative resume designer.

## Shared Application Workspace

Before substantial CV work, check the current workspace for:

- `application-profile.md`
- `application-tracker.md`
- `AGENTS.md`

If present, read the profile and tracker first. Treat them as the source of truth, then apply the latest user correction from the current conversation. If the CV work changes a stable fact, propose an update for `application-profile.md`. If it changes target status, material status, missing evidence, or next actions, update or propose an update for `application-tracker.md`.

## Default Rules

- No photo by default.
- No pronouns or first-person phrasing such as `I`, `my`, `we`, or `our`.
- No date of birth, age, gender, marital status, religion, race, passport number, national ID, full home address, or irrelevant personal information.
- No skill bars, charts, headshot, icons, emoji, text boxes, multi-column layouts, heavy colors, or decorative graphics.
- Use a plain text-first document that survives PDF/DOCX parsing.
- Use action verbs and evidence. Avoid weak phrases such as `responsible for`, `helped with`, `worked on`, or `participated in` unless followed by a concrete contribution.
- Quantify truthfully: result metrics, dataset size, users, time saved, accuracy, F1/AUC, latency, team size, report length, number of experiments, code modules, tickets, samples, or courses. If exact results are unknown, quantify inputs or scope instead of inventing outputs.
- Keep technical claims interview-defensible. Do not add tools, methods, publications, awards, or leadership roles the applicant cannot explain.

## CV Type Selection

Choose the document type before drafting:

| Use Case | Default Length | Focus |
|---|---:|---|
| Taught master's application | 1-2 pages | education, relevant coursework, projects, internships, skills, awards |
| Research master's / MPhil / PhD | 2-4 pages if evidence exists | research, FYP, methods, supervisors, publications, proposal fit |
| Internship / job-adjacent application | 1 page for most students | target role keywords, projects, internships, technical skills |
| General job application | 1 page for early career, 1-2 for experienced applicants | target role keywords, achievements, impact, skills |
| Scholarship / fellowship | 1-3 pages depending on instructions | education, honors, service, leadership, research, impact |
| Faculty/postdoc academic CV | longer if needed | comprehensive publications, grants, teaching, service |

If a portal specifies a page limit or format, follow the official instruction.

## Recommended Section Order

For current students and recent graduates:

1. Name and contact
2. Education
3. Selected Experience, Research, Projects, or Portfolio Work
4. Internship / Professional Experience
5. Publications / Presentations / Exhibitions, if real
6. Awards / Honors / Competitions / Scholarships
7. Skills, grouped by relevance
8. Leadership / Service / Activities, only if relevant
9. References, only if the application asks for them on the CV

For research-heavy MPhil/PhD applications, move `Research Experience` above or immediately after `Education`, and include `Research Interests` only when it is specific and credible.

## Header Rules

Include:

- Full name
- Professional email
- Phone number, if appropriate
- City/country or general location, if useful
- LinkedIn, GitHub, personal website, portfolio, Google Scholar, or ORCID only if relevant and polished

Exclude:

- Photo
- Full street address
- Personal identity details
- Multiple personal social media links
- Decorative title such as `Curriculum Vitae`

## Education Rules

Be truthful and consistent:

- Use the official institution wording required by the application portal or employer form.
- Include degree, major, institution, expected graduation date, and CGPA when strong.
- Include ranking only when verified or when ranking proof can be requested.
- Include relevant coursework only when it supports target fit; group by theme rather than listing everything.
- For Europe/Germany, course descriptions, credits, and prerequisite fit may matter more than a polished CV line.

## Experience And Project Bullets

Use this pattern:

`Action verb + method/tool/task + scope/evidence + result or relevance`

Good graduate-application bullets can show:

- Research question or technical problem
- Dataset, system, lab method, codebase, or security environment
- Personal contribution
- Tools and methods
- Result, evaluation, deliverable, or current progress
- Fit with target program or research direction

Adapt bullets to the applicant's field. Do not force every field into the same style.

Examples:

- Technical/STEM: `Developed [system/model/experiment] using [tools/methods], evaluating [metric/output] across [scope].`
- Business/management: `Analyzed [market/customer/operation] data to identify [insight], supporting [decision/report/process] for [stakeholder].`
- Social science/policy: `Conducted [literature review/interviews/data analysis] on [topic], producing [paper/report/presentation] with [scope].`
- Design/media/portfolio fields: `Created [campaign/prototype/content] for [audience/context], applying [method/tool] and delivering [output/result].`
- Research: `Investigated [question] under [supervisor/course/lab], using [method] to produce [report/code/dataset/poster/paper].`

## Tailoring Workflow

1. Identify target program, degree type, and field.
2. Extract required or preferred evidence from the official page or user-provided brief.
3. Select the strongest matching experiences from profile/tracker.
4. Reorder sections so the most relevant evidence appears early.
5. Rewrite bullets with action verbs, methods, scope, and results.
6. Remove weak, generic, private, or unsupported material.
7. Return missing evidence questions instead of inventing content.

## Quality Checklist

- The first half-page proves fit for the target program.
- Education, GPA, degree title, dates, and institution name match the portal and transcript.
- Each project/research item states what the applicant personally did.
- Technical skills are backed by courses, projects, internships, or research.
- Bullets use action verbs and avoid pronouns.
- Metrics are truthful, conservative, and explainable.
- No photo, date of birth, marital status, full address, or irrelevant personal details.
- The CV can be parsed as plain text and still make sense.
- The draft has a master version and a target-specific version when needed.

## Output Format

Return:

1. CV diagnosis: current purpose, target, and likely length.
2. Missing facts needed for a stronger CV.
3. Recommended section order.
4. Draft CV or revised sections.
5. Bullet rewrite table with before/after when editing an existing CV.
6. Formatting and privacy checklist.
7. Profile/tracker update block.
