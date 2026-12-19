---
name: software-documentation-qa
description: Create, revise, or audit software engineering reports, SRS-related documentation, UML diagrams, implementation evidence, and non-functional requirement measurements. Use when reconciling documentation with source code, matching reference templates, or checking recurring documentation defects.
---

# Software Documentation QA

## Core rules
- Preserve the distinction between specified requirements, implemented behavior, and verified results. Never silently reconcile contradictions or invent evidence.
- Treat user-approved requirements and reference templates as normative for intended behavior and presentation respectively; use source code, configuration, schema, and tests to establish implementation facts. Existing diagrams are references, not proof.
- Do not modify application behavior, requirements, or unrelated files to make documentation appear consistent. Report discrepancies.
- Preserve scope and existing project conventions. Ask only when an unresolved conflict materially affects the deliverable.

## Workflow
1. Identify requested deliverables, audience, scope, SRS version, source revision, existing diagrams, reference document, and available execution environment. Record missing inputs.
2. Inspect relevant implementation and requirements before drafting. Trace claims to concrete files, symbols, requirements, or observed results. Distinguish static inspection from runtime verification.
3. Load only relevant references:
   - Diagrams: `references/diagram-standards.md`.
   - Screenshots, runtime evidence, performance: `references/evidence-and-measurement.md`.
   - Report structure and formatting: `references/document-standards.md`.
4. Create or revise only requested artifacts. For diagram creation, editing, or validation, discover and load `drawio-skill` first. Follow its workflow. If unavailable, disclose the blocker; do not claim its checks passed or silently substitute another tool.
5. Run applicable checks in `references/quality-checklist.md`. Prefer existing deterministic validators and safe, reproducible tests. Inspect rendered outputs when rendering is available.
6. Correct defects within scope and repeat affected checks. Report remaining failures, unverified items, discrepancies, and assumptions. Do not mark a blocked check as passed.

## Feedback and regression prevention
Translate explicit user corrections into reusable, testable rules. Apply them to the current deliverable and check for the same defect in other affected sections within scope. Propose updates to the relevant reference or validator; persist changes only when authorized. Do not create arbitrary Markdown files or duplicate rules. Prefer automated checks when reliable and proportionate; retain manual semantic review where automation cannot establish correctness.

## Completion
Return the requested artifacts and a concise summary of changes, verification performed, and unresolved issues. Keep review logs in the response unless the user requests a separate file. Do not claim completion of checks that were not executed.
