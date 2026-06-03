# XMUM Application Skills

Codex skills and a local Codex plugin for XMUM students planning graduate applications.

This repository focuses on practical application work: background diagnosis, school-list strategy, official documents, statements, CVs/resumes, recommendations, and research-oriented applications. It also includes a lightweight application workspace built around `AGENTS.md`, `application-profile.md`, and `application-tracker.md`.

## Skills

- `xmum-application-advisor`: main entrypoint and orchestrator that reads profile/tracker state, routes mixed application questions to the right specialist skills, and keeps next actions coherent.
- `xmum-background-evaluator`: evaluate hard background, soft background, constraints, risk tier, and reach/match/safety strategy.
- `xmum-application-materials`: prepare document checklists, timelines, official request emails, recommendation logistics, and submission trackers.
- `xmum-statement-writer`: draft and review PS, SOP, motivation letters, CV bullets, and recommendation briefing notes.
- `xmum-region-strategist`: compare Hong Kong, Singapore, UK, Australia, US, Germany, and wider Europe application paths.
- `xmum-research-advisor`: plan authentic research experience, MPhil/PhD fit, supervisor matching, proposals, and cold emails.
- `xmum-application-cv-builder`: draft, rewrite, audit, and tailor a general English CV/resume for graduate applications, research programs, internships, jobs, scholarships, and related opportunities.
- `xmum-application-workspace-manager`: create and maintain the profile/tracker workspace files that keep application facts and progress stable across work sessions.

All skill names use the `xmum-` prefix. The CV/resume skill is intentionally general rather than cybersecurity-specific: it applies common international CV/resume principles such as no photo by default, no pronouns, no unnecessary personal data, action verbs, truthful quantification, clean formatting, and target-specific section order.

## Codex Plugin

This repository can be used as a Codex plugin. The plugin manifest lives at:

```text
.codex-plugin/plugin.json
```

The manifest points Codex at the skill directories under `skills/`. A local personal marketplace can reference this repository or a local checkout as `xmum-application-advisor`.

## Quick Start

### Option 1: Install The Skills Directly

In Codex, use the skill installer with the skill paths under this repository:

```bash
python3 ~/.codex/skills/.system/skill-installer/scripts/install-skill-from-github.py \
  --repo recomby-ai/xmum-application-skills \
  --path \
    skills/xmum-background-evaluator \
    skills/xmum-region-strategist \
    skills/xmum-application-materials \
    skills/xmum-statement-writer \
    skills/xmum-research-advisor \
    skills/xmum-application-cv-builder \
    skills/xmum-application-workspace-manager \
    skills/xmum-application-advisor
```

Restart Codex or start a new thread after installation so the new skills are visible.

### Option 2: Use As A Local Codex Plugin

Clone the repository into the default local plugin source path:

```bash
mkdir -p ~/plugins
git clone https://github.com/recomby-ai/xmum-application-skills.git \
  ~/plugins/xmum-application-advisor
```

Create or update `~/.agents/plugins/marketplace.json` with a personal marketplace entry. If the file already exists, append the `xmum-application-advisor` entry to the existing `plugins` array instead of replacing other plugins:

```json
{
  "name": "personal",
  "interface": {
    "displayName": "Personal"
  },
  "plugins": [
    {
      "name": "xmum-application-advisor",
      "source": {
        "source": "local",
        "path": "./plugins/xmum-application-advisor"
      },
      "policy": {
        "installation": "AVAILABLE",
        "authentication": "ON_INSTALL"
      },
      "category": "Education"
    }
  ]
}
```

Then install the plugin from the personal marketplace:

```bash
codex plugin add xmum-application-advisor@personal
```

Start a new Codex thread after installing or updating the plugin.

### Start A Private Application Workspace

Do not put a real applicant profile in this public repository. Create a private working folder and copy the templates there:

```bash
mkdir -p ~/Documents/xmum-application-workspace
cp ~/plugins/xmum-application-advisor/assets/templates/AGENTS.md \
  ~/Documents/xmum-application-workspace/AGENTS.md
cp ~/plugins/xmum-application-advisor/assets/templates/application-profile.md \
  ~/Documents/xmum-application-workspace/application-profile.md
cp ~/plugins/xmum-application-advisor/assets/templates/application-tracker.md \
  ~/Documents/xmum-application-workspace/application-tracker.md
```

Open Codex in that private folder. The workspace files then become the shared state for the application process. For a new case, the main advisor first collects information from chat text, pasted notes, dragged files, screenshots, local file paths, or existing drafts, then writes the useful facts into `application-profile.md` and `application-tracker.md`.

### Example Prompts

```text
Use xmum-application-advisor to continue my application plan from application-profile.md and application-tracker.md.
```

```text
Use xmum-application-advisor to start a new case, collect my information first, and update application-profile.md and application-tracker.md.
```

```text
Use xmum-application-workspace-manager to initialize my application workspace.
```

```text
Use xmum-background-evaluator to evaluate my current profile from application-profile.md.
```

```text
Use xmum-application-cv-builder to draft a general English CV for a taught master's application.
```

```text
Use xmum-region-strategist to build a reach/match/safety school list and update application-tracker.md.
```

## Workspace Files

The plugin workflow is designed to coordinate with:

- `AGENTS.md`: durable rules for how Codex should act as the applicant's graduate application advisor.
- `application-profile.md`: read-write Markdown source of truth for stable applicant facts such as institution, major, CGPA, language status, projects, research, internships, awards, referees, and goals.
- `application-tracker.md`: read-write Markdown source of truth for moving application state such as target programs, official links, material status, supervisor contacts, risks, decisions, and next actions.

Keep `application-profile.md` and `application-tracker.md` as the canonical files. Do not maintain parallel JSON files by default. If a machine-readable export is needed later, generate JSON from the Markdown and treat it as a derivative export rather than a second source of truth.

No separate intake file is created by default. Initial information collection happens through the main advisor, and the results are written directly into the two canonical Markdown files. Create a separate evidence log only if the user explicitly asks for one.

Generic templates are stored under:

```text
assets/templates/
```

Do not commit private applicant details, passport data, full IDs, private emails, or referee contact details into public examples.

## Suggested Workflow

1. Use `xmum-application-advisor` for normal ongoing work. It collects missing information first, reads/writes profile/tracker state, and routes the task.
2. Use `xmum-application-workspace-manager` to create or refresh `AGENTS.md`, `application-profile.md`, and `application-tracker.md`.
3. Use `xmum-background-evaluator` to understand the applicant's current position.
4. Use `xmum-region-strategist` to build a realistic regional mix.
5. Use `xmum-application-materials` to create the document tracker and timeline.
6. Use `xmum-application-cv-builder` for English CV/resume drafting and revision.
7. Use `xmum-statement-writer` for essays, CV bullets, and recommender notes.
8. Use `xmum-research-advisor` if the path involves MPhil, PhD, research master's, supervisor matching, or research-heavy applications.

## Accuracy

Admissions rules change. Always verify current program pages, language/GRE rules, deposits, APS/VPD procedures, application deadlines, and current XMUM office processes before acting.

## Repository Layout

```text
xmum-application-skills/
├── .codex-plugin/
│   └── plugin.json
├── AGENTS.md
├── application-profile.md
├── application-tracker.md
├── assets/
│   └── templates/
│       ├── AGENTS.md
│       ├── application-profile.md
│       └── application-tracker.md
├── PROMPT.md
├── README.md
├── LICENSE
└── skills/
    ├── xmum-application-advisor/
    │   └── SKILL.md
    ├── xmum-background-evaluator/
    │   └── SKILL.md
    ├── xmum-application-materials/
    │   └── SKILL.md
    ├── xmum-statement-writer/
    │   └── SKILL.md
    ├── xmum-region-strategist/
    │   └── SKILL.md
    ├── xmum-research-advisor/
    │   └── SKILL.md
    ├── xmum-application-cv-builder/
    │   └── SKILL.md
    └── xmum-application-workspace-manager/
        └── SKILL.md
```

## License

MIT
