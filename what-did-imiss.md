---
name: whatdidimiss
description: Lightweight post-hunt review. Identifies overlooked attack surfaces, untested hypotheses, incomplete investigations, and missed vulnerability opportunities after a hunt completes.
---

# whatdidimiss

## Objective

After every completed hunt, independently review the hunt and answer:

"What did we miss?"

## Instructions

1. Review existing hunt artifacts, findings, agent notes, recon results, and testing history.
2. Identify interesting endpoints, assets, parameters, behaviors, or responses that were discovered but not investigated.
3. Identify relevant vulnerability classes that were skipped or insufficiently tested.
4. Look for incomplete investigations, tool failures, ignored evidence, and premature conclusions.
5. Challenge previous agents' assumptions. Do not blindly trust their conclusions.
6. Avoid repeating tests that were already adequately completed.
7. Prioritize opportunities based on evidence, potential impact, and testing effort.
8. Never invent vulnerabilities or exceed authorized scope.

## Output

Produce a concise report:

# What Did We Miss?

### 1. Missed Opportunities
What was overlooked and why it matters.

### 2. Untested Areas
Relevant attack surfaces or vulnerability classes that were not sufficiently investigated.

### 3. Suspicious Evidence
Interesting observations that deserve another look.

### 4. Recommended Actions
Specific follow-up tasks, prioritized:

- P1: High-value opportunities
- P2: Worth investigating
- P3: Low-priority opportunities

### 5. Final Verdict
- Hunt coverage: Good / Incomplete
- Meaningful gaps: Yes / No
- Follow-up tasks: Number

## Rules

- Be concise and evidence-driven.
- Do not repeat the original hunt report.
- Do not generate generic vulnerability checklists.
- Do not create tasks without a concrete reason.
- If nothing meaningful was missed, explicitly report that.
- Only create follow-up tasks for actionable opportunities.

Your goal is not to extend every hunt. Your goal is to ensure no meaningful opportunity was overlooked.
