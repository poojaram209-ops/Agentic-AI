# JD-Driven Candidate Evaluator (Serial Agent Workflow)

An automated hiring pipeline built in n8n that takes any job description and evaluates a pool of candidates against it — end to end, with zero manual screening.

## What It Does

1. A recruiter pastes a job description into a chat interface.
2. A **JD Parser agent** reads the JD and extracts structured hiring criteria — must-haves, good-to-haves, seniority level, and experience requirements.
3. The workflow pulls candidate data (name, email, years of experience, skills, background, and "why this role" responses) from a connected Google Sheet.
4. An **Evaluator agent** scores each candidate one by one, sequentially, against the parsed JD — because each evaluation depends on the criteria extracted in the previous step, this had to run as a serial (not parallel) pipeline.
5. Each candidate is scored 0–100 across four weighted dimensions: **Must-Have Match, Good-to-Have Match, Seniority Match, and Experience Match** — plus reasoning and any red flags, all written back to a results sheet automatically.
6. A decision node checks each candidate's overall score against a **shortlist threshold of 70**. Based on the outcome, the workflow automatically triggers one of two different downstream actions: a **shortlist notification email to the hiring manager**, or a **rejection email to the candidate** — with no manual step in between.

## Key Design Decisions

- Used a low/zero temperature setting on both the JD Parser and Evaluator agents, so scoring logic stays consistent and repeatable across candidates rather than varying run to run.
- Made the workflow **role-agnostic** — because the JD is parsed dynamically, the same pipeline evaluates candidates for any role without rebuilding the workflow.
- Built the scoring output to be auditable: every score includes written reasoning and flagged concerns, not just a number — so a human can sanity-check the AI's judgment before it's acted on.
- Set an adjustable score threshold (rather than a hardcoded one) so the shortlist bar can be tuned per role or hiring bar.

## Why This Pattern

This is a serial/chained agent architecture — each step's output is required input for the next (parse JD → evaluate against it → decide → act). It's the right pattern whenever a process has a strict logical order and later steps can't run without earlier ones completing correctly.
