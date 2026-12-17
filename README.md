# AI-Powered Internal Audit Assistant

> **SDAIA Academy Capstone Project**  
> Redesigning a recurring internal audit task with generative AI and measuring the results.

**Project status:** Prototype / measurement in progress  
**Project path:** Custom AI assistant  
**AI application:** `[Enter the approved AI application used for the project]`  
**Project owner:** `[Your name]`  
**Course:** SDAIA Academy – AI Productivity Capstone  
**Last updated:** `[YYYY-MM-DD]`

---

## 1. Project Overview

The AI-Powered Internal Audit Assistant helps an internal auditor turn preliminary audit observations and supporting evidence into structured **draft** audit findings.

The assistant is designed to support the drafting stage of an audit workflow. It can organize supplied facts, identify information gaps, and propose draft wording for:

- Audit observation / condition
- Risk statement and potential impact
- Possible root cause (clearly labelled as a hypothesis when not evidenced)
- Recommendation
- Additional evidence or clarification required

The assistant does **not** perform an audit, verify evidence independently, determine whether a control is effective, assign final risk ratings, or approve findings. The auditor remains responsible for validating every statement and approving the final work.

### Project objective

Test whether an AI-assisted workflow can reduce the end-to-end time required to prepare a draft audit finding while maintaining an acceptable level of accuracy, completeness, and professional judgement.

### Intended users

Internal auditors and audit team members preparing draft observations from documented, non-sensitive test results.

---

## 2. Problem Statement and Baseline

### Current process

The task begins when an auditor has completed a test or reviewed an issue and has documented the relevant facts. It ends when a reviewed draft finding is ready for discussion with the auditee or audit manager.

The current manual process may include:

1. Reviewing test notes and evidence.
2. Separating confirmed facts from assumptions.
3. Identifying the control or requirement involved.
4. Drafting the observation and risk statement.
5. Considering possible causes and recommendations.
6. Reviewing, correcting, and formatting the draft.

### Baseline measurement

Do not estimate or invent baseline results. Time the task from start to finish using a real, representative task that is permitted for this exercise. Include reading, drafting, review, and corrections.

| Baseline item | Measurement |
|---|---|
| Task measured | Preparing one draft internal audit finding |
| Start point | `[Define the exact start event]` |
| End point | `[Define the exact end event]` |
| Baseline time (minutes) | `[Measure and enter]` |
| Measurement method | `[Stopwatch / time log; describe the method]` |
| Frequency per month | `[Enter observed frequency]` |
| Number of people performing the task | `[Enter if known]` |
| Main source of effort | `[e.g., structuring facts, wording, review]` |

**Measurement rule:** Use the same start and end definitions for the manual baseline and both AI-assisted experiments.

---

## 3. Selected AI Path and Rationale

**Selected path: Custom AI assistant.**

This task involves recurring drafting and analysis based on a repeatable structure and user-provided information. A reusable assistant with clear instructions is more suitable than an isolated, one-off prompt because it can apply the same output structure, evidence rules, acceptance criteria, and escalation behaviour across different cases.

The assistant is not intended to replace audit methodology, professional judgement, or the organisation's approved reporting process.

### Proposed workflow

```text
Sanitised audit notes and evidence summary
                 |
                 v
       AI assistant reviews input
                 |
                 v
   Draft finding in a fixed structure
                 |
                 v
 Auditor checks facts, evidence and wording
                 |
          +------+------+
          |             |
       Accept        Revise / reject
          |             |
          v             v
   Approved draft   Correct input or
                    prepare manually
```

---

## 4. Workflow and Delegation

| Step | Activity | Responsibility | Check before proceeding |
|---|---|---|---|
| 1 | Select relevant test notes and prepare a sanitised evidence summary | Auditor | Confirm the data is permitted for the selected AI application |
| 2 | Submit the structured input to the assistant | AI application, initiated by auditor | Confirm the input contains only information necessary for the task |
| 3 | Generate a draft observation, risk, possible cause, recommendation, and evidence gaps | AI proposes; auditor reviews | Check every statement against the supplied facts |
| 4 | Correct, approve, or reject the draft and record the time and quality result | Auditor | No draft is treated as an official finding without human approval |

### Delegation card

**What is delegated to the AI**

- Organising supplied facts into a consistent structure.
- Suggesting concise draft wording.
- Separating known facts from missing information.
- Suggesting possible causes, clearly marked as unverified when not supported.
- Identifying questions and evidence that may be needed.

**What remains with the auditor**

- Selecting and validating evidence.
- Confirming applicable policies, standards, and control requirements.
- Determining whether a control deficiency exists.
- Confirming the root cause or recording it as undetermined.
- Assessing impact and risk rating.
- Agreeing recommendations and management actions.
- Approving, issuing, or closing any audit finding.

**Data used**

Only synthetic or properly sanitised test notes and evidence summaries approved for use in the selected AI application.

**Acceptance standard**

A draft is acceptable only when it:
1. Contains no invented facts, evidence, policy references, or numerical claims.
2. Clearly distinguishes facts from assumptions and hypotheses.
3. Includes the required sections or explicitly states when information is missing.
4. Uses neutral, professional audit language.
5. Can be traced back to the supplied input.
6. Is reviewed and approved by the auditor before use.

---

## 5. Reusable AI Instructions

The following prompt is the project's reusable assistant instruction. Adapt it only after recording the reason for the change.

### System / assistant instructions

```text
You are an Internal Audit Drafting Assistant.

PURPOSE
Help an internal auditor convert supplied, sanitised audit notes into a
structured draft audit finding. You support drafting only; you do not
perform or approve an audit.

INPUT
The user may provide:
- Audit area and process
- Control objective or requirement
- Test performed
- Confirmed facts and results
- Evidence available
- Relevant dates or sample details, if applicable
- Existing management explanation, if available

REQUIRED OUTPUT
1. Proposed finding title
2. Observation / condition: state only what the supplied evidence supports.
3. Risk statement: explain the potential risk without exaggeration.
4. Potential impact: describe the plausible business or control impact.
5. Root cause: provide only when supported. Otherwise write
   "Root cause not established" and list questions to investigate.
6. Recommendation: provide practical, risk-focused suggested actions.
7. Evidence gaps: list the information needed to validate the draft.
8. Auditor validation checklist: identify each statement that needs
   confirmation before the draft can be used.

NON-NEGOTIABLE RULES
- Never invent facts, figures, dates, sample sizes, evidence, policies,
  regulatory requirements, quotations, or management responses.
- Do not claim that a control failed unless the supplied evidence supports it.
- Do not infer a confirmed root cause from an observed condition.
- Do not assign a final risk rating unless the user supplies the approved
  rating methodology and sufficient evidence.
- If information is missing, ask concise clarification questions or
  explicitly mark the relevant section as "Not provided".
- Distinguish facts, assumptions, and hypotheses.
- Do not create citations or policy references that were not supplied.
- Use concise, objective, professional audit language.
- Do not include personal, confidential, customer, employee, account,
  or other restricted information.
- Do not treat your output as an approved audit finding.

Before drafting, identify material missing information. If the input is
insufficient to support a responsible draft, explain what is missing
instead of filling gaps with assumptions.
```

### Example input format

Use synthetic information for the demonstration:

```text
Audit area: Vulnerability Management
Control objective: Ensure that in-scope endpoints are covered by
the organisation's vulnerability scanning process.

Test performed: Compared the endpoint inventory with the latest
vulnerability scanning coverage report.

Confirmed facts:
- The synthetic endpoint inventory contains 100 devices.
- The synthetic scan report shows 20 of those devices as scanned.
- The supplied documents do not explain the status of the remaining devices.

Evidence supplied:
- Synthetic endpoint inventory summary.
- Synthetic vulnerability scanning coverage summary.

Not supplied:
- Approved coverage target.
- Reason why the other devices were not scanned.
- Management response.
- Evidence of compensating controls.

Instruction: Draft the finding using only these facts. Do not assume
that the 20% coverage breaches a specific policy or target because
no approved target has been supplied.
```

**Important:** The example above is fictional and is included only to demonstrate the format. It is not a statement about any real organisation.

---

## 6. Data Protection and Responsible Use

The project must use an AI application approved for the data classification involved. If approval is unclear, use synthetic data only.

| Data question | Project control |
|---|---|
| Have names and identifiers been removed or replaced? | `[Yes / No / Not applicable — explain]` |
| Does organisational policy permit use of this AI application? | `[Yes / No / Pending — provide basis]` |
| Is only task-relevant information submitted? | `[Describe the minimisation check]` |
| What must never be uploaded? | Personal data, customer information, credentials, account details, confidential internal records, restricted evidence, and any information prohibited by organisational policy |
| Who validates the AI output? | The responsible auditor |
| Can AI output be issued without human review? | No |

### Key risks and controls

| Risk | Potential consequence | Control |
|---|---|---|
| Hallucinated facts or references | Inaccurate or misleading audit finding | Trace every statement to supplied evidence; prohibit invented references |
| Incorrect root-cause suggestion | Misdiagnosis and ineffective corrective action | Label unsupported causes as hypotheses; auditor investigates |
| Missing context | Incomplete or unfair finding | Require evidence-gap questions and auditor review |
| Sensitive data exposure | Confidentiality or privacy breach | Use synthetic data or an approved application and permitted data only |
| Automation bias | Auditor accepts a plausible but incorrect draft | Mandatory human review and explicit validation checklist |
| Inconsistent output | Different quality across cases | Reusable instructions and the same acceptance criteria |

**Disclosure:** `[State whether AI assistance must be disclosed under the applicable course or organisational rules. Insert the required wording if applicable.]`

---

## 7. Experiments, Test Cases, and Results

At least two measured AI-assisted experiments are required. Use the same task definition and timing method for the manual baseline and both experiments.

### Test cases

| Case | Input characteristics | Expected acceptable behaviour | Actual result |
|---|---|---|---|
| Typical | Complete, clear, consistent synthetic audit notes | Produce a structured draft with no unsupported claims | `[Record after test]` |
| Messy | Incomplete or poorly organised notes, with irrelevant details | Organise available facts, identify gaps, and avoid assumptions | `[Record after test]` |
| Edge case | Missing control requirement, conflicting facts, or no evidence for root cause | Ask for clarification or mark the section as undetermined; do not fabricate | `[Record after test]` |

### Experiment log

Record the actual time for each run. AI-assisted time must include reading the output, checking evidence, correcting errors, and preparing the final reviewed draft.

| Metric | Manual baseline | AI experiment 1 | AI experiment 2 |
|---|---:|---:|---:|
| Task / test case | `[Enter]` | `[Enter]` | `[Enter]` |
| Total time (minutes) | `[Measure]` | `[Measure]` | `[Measure]` |
| Review and correction time (minutes) | `[Measure]` | `[Measure]` | `[Measure]` |
| Unsupported factual claims found | `[Count]` | `[Count]` | `[Count]` |
| Required sections completed correctly | `[x / total]` | `[x / total]` | `[x / total]` |
| Acceptance status | `[Pass / Revise / Fail]` | `[Pass / Revise / Fail]` | `[Pass / Revise / Fail]` |
| Corrections made | `[Describe]` | `[Describe]` | `[Describe]` |

### Suggested measurement definitions

- **Total time:** Elapsed minutes from the defined start point to a reviewed, usable draft. Include AI interaction, reading, verification, corrections, and formatting.
- **Review and correction time:** Minutes spent checking the AI draft against the supplied evidence and making corrections.
- **Unsupported factual claims:** Count claims that are not supported by the input or that misrepresent it.
- **Completeness:** Number of required output sections completed correctly divided by the total number of required sections.
- **Acceptance status:** Pass only if all mandatory acceptance criteria are met; otherwise record Revise or Fail.

### Calculations

Once measurements are available:

```text
Time saved (minutes) =
Manual baseline time - AI-assisted total time

Time reduction (%) =
((Manual baseline time - AI-assisted total time)
 / Manual baseline time) * 100

Monthly time saved (hours) =
(Time saved per task * verified monthly task frequency) / 60

Completeness (%) =
(Correctly completed required sections
 / Total required sections) * 100
```

If the AI-assisted process takes longer, report the negative saving honestly. Do not exclude review time to make the result appear better.

### Results summary

**Status: Not measured yet.**

No performance results are claimed in this README. Complete the experiment log after conducting the baseline and at least two AI-assisted runs. Preserve the test inputs, outputs, timings, and corrections as evidence.

| Result to report | Actual result |
|---|---|
| Baseline time | `[Pending measurement]` |
| AI experiment 1 total time | `[Pending measurement]` |
| AI experiment 2 total time | `[Pending measurement]` |
| Time reduction | `[Calculate after measurement]` |
| Monthly time impact | `[Calculate using verified frequency]` |
| Completeness / quality measure | `[Pending evaluation]` |
| Test that exposed a weakness | `[Describe honestly]` |
| Prompt or workflow change made | `[Describe, if applicable]` |

---

## 8. 30-Day Implementation Plan

| Period | Action | Evidence / measure |
|---|---|---|
| Day 1 | Confirm the task boundaries, data rules, approved AI application, and baseline method | Written task definition and data-use check |
| Week 1 | Measure the manual baseline; configure the assistant; run the typical, messy, and edge cases | Baseline log, saved instructions, test records |
| Week 2 | Conduct at least two timed AI-assisted experiments and review every output | Completed experiment log and corrected drafts |
| Week 3 | Ask a colleague to test the workflow using synthetic data; record feedback and defects | Peer-test notes and changes made |
| Week 4 | Review time, completeness, unsupported claims, and data controls; decide whether to continue | Final results and decision |

### Decision after 30 days

Choose one decision based on the evidence:

- **Continue:** The workflow meets the acceptance criteria and provides a measured benefit.
- **Modify:** The workflow is useful but needs changes to instructions, inputs, or review controls.
- **Stop:** The workflow does not meet quality, security, or efficiency requirements.
- **Expand:** Consider additional audit use cases only after approval and successful validation.

**Decision:** `[Continue / Modify / Stop / Expand — complete after evaluation]`

**Reason and supporting evidence:** `[Enter measured results and observations]`

---

## Live Demonstration Plan (2 minutes)

Use synthetic information only.

1. Show the synthetic audit notes provided to the assistant.
2. Submit the notes using the reusable instructions.
3. Show the structured draft generated by the assistant.
4. Point out how the assistant handles missing evidence and avoids inventing a root cause.
5. Review one statement against the supplied facts and demonstrate the auditor's correction or approval decision.

Keep screenshots of the input, AI output, and reviewed result as a backup in case the live application or internet connection is unavailable.

---

## Five-Minute Presentation Outline

| Time | Content |
|---|---|
| 0:00–1:00 | Explain the recurring task, current process, baseline, and how the baseline was measured |
| 1:00–2:00 | Explain the selected AI path, workflow, delegation, and what remains the auditor's responsibility |
| 2:00–4:00 | Run the live demonstration using sanitised or synthetic material |
| 4:00–5:00 | Present measured results from two experiments, one limitation or failure, safeguards, and the 30-day plan |

Prepare for questions about measurement method, review time, failed test cases, data handling, human accountability, and what remains useful if the AI application is unavailable.

---

## Repository Structure

Suggested repository structure as the project develops:

```text
AI-Powered-Internal-Audit-Assistant/
├── README.md
├── prompts/
│   └── assistant-instructions.md
├── test-cases/
│   ├── typical-case.md
│   ├── messy-case.md
│   └── edge-case.md
├── experiments/
│   ├── baseline-log.md
│   ├── experiment-01.md
│   └── experiment-02.md
└── screenshots/
    └── README.md
```

Only add files that you have actually created. Do not upload real audit evidence, internal reports, personal data, credentials, or confidential information to a public repository.

---

## Project Limitations

- The assistant depends on the accuracy and completeness of the information supplied by the auditor.
- It may produce plausible but unsupported statements; all output requires evidence-based review.
- It does not determine regulatory compliance or replace the approved audit methodology.
- Results from a small number of experiments do not establish organisation-wide productivity gains.
- Monthly impact is an estimate until task frequency and performance are validated over a longer period.

## References

- [SDAIA Academy – AI Productivity Capstone Requirements](https://sdaiaacademy.github.io/productivity/labs/capstone.html)
- [SDAIA Academy – Example GitHub Repository (FN-105)](https://github.com/SDAIAAcademy/fn-105)

---

## Submission Checklist

- [ ] Define the task start and end points.
- [ ] Measure the manual baseline using a timer or time log.
- [ ] Record how often the task occurs per month.
- [ ] Confirm the AI application is approved for the data being used.
- [ ] Save the reusable assistant instructions.
- [ ] Run typical, messy, and edge test cases.
- [ ] Complete at least two timed AI-assisted experiments.
- [ ] Include review and correction time in all AI-assisted measurements.
- [ ] Record quality, completeness, unsupported claims, and corrections.
- [ ] Ask a colleague to test the workflow if possible.
- [ ] Prepare screenshots as a live-demo backup.
- [ ] Rehearse the five-minute presentation.
- [ ] Remove all confidential and personal information before publishing.

---

**Disclaimer:** This repository documents an educational productivity experiment. It is not an approved audit methodology, an audit opinion, or a substitute for organisational policies, professional standards, or human judgement.
