# AI for Structured Requirements & Manual Test Generation – AI Playbook

* **Version**: v1.0
* **Author**: Idaika Iglesias
* **Last Updated**: 2026-02-15
* **Status**: Published

---

## 1. Purpose & Outcome

* **Business goal**:
  Use AI to transform high-level or ambiguous requirements into structured, traceable specifications and automatically generate manual test cases from them, reducing QA effort while increasing standardization and quality.

* **Expected outcome**:
  * Estimated 60%–90% time savings in manual test case design (based on author's own experience, not a controlled study).
  * Improved productivity in QA and cross-functional teams.
  * Standardized and scalable QA process.
  * Better test coverage, including edge cases and negative scenarios.
  * Improved traceability between requirements and test cases.
  * Reduced human error in requirement interpretation.

* **Where used in process**:
  * During requirement analysis phase.
  * Before test design activities.
  * In early development stages to clarify expected behavior.
  * As part of QA documentation and validation workflow.

---

## 2. Scope & Roles

### In scope
* Transforming vague or high-level requirements into:

  * Structured
  * Uniquely identified
  * Testable specifications
* Automatically generating manual test cases from structured requirements.
* Storing generated artifacts directly in the repository.
* Ensuring versioning and traceability from day one.

### Out of scope
* Replacing human validation of requirements.
* Fully automated test execution.
* Eliminating QA review or governance.
* Generating production code automatically.

### Users
* QA Engineers – generate structured requirements and manual test cases.
* Developers – use structured requirements to better understand expected behavior.
* Product Owners / Analysts – clarify ambiguity in early stages.

### Best fits for
* Projects with unstructured or high-level requirements.
* Organizations aiming for QA standardization and traceability.
* Cross-functional teams that want earlier validation of business rules and edge cases.

---

## 3. Prerequisites

### Data & documentation

* Raw or high-level requirements.
* Access to project repository.


### Recommended standards
* Naming conventions for traceability.
* Well-defined prompts for both GitHub Copilot agents.


### Access & tools
* Visual Studio Code (or compatible IDE).
* GitHub Copilot (Business or Enterprise recommended). AI usage aligned with your organization's AI usage policy.
* Repository access with write permissions.


---

## 4. Implementation Instructions
### Data & Tools

**Inputs**
* High-level requirement file (e.g., Markdown).
* Business assumptions and clarifications.

**Outputs**
* Structured requirement files:

  ```
  docs/requirements/REQ-XXX.md
  ```
* Manual test case files:

  ```
  docs/test-cases/REQ-XXX.testcases.md
  ```

**Tooling stack**
* IDE: Visual Studio Code
* AI Tool: GitHub Copilot Chat
* Copilot Modes: Agent
* Storage: Repository-level custom agents

**AI License**
* GitHub Copilot Business or Enterprise (recommended).
* Free/Pro possible depending on compliance and policy.

---

### Step-by-Step Workflow

| #  | Step                             | What user does                                                                                    |
| -- | -------------------------------- | ------------------------------------------------------------------------------------------------- |
| 1  | Open VS Code                     | Open the project repository in Visual Studio Code.                                                |
| 2  | Enable Copilot Chat              | Ensure GitHub Copilot Chat is active.                                                             |
| 3  | Select Agent Mode                | Switch from Ask/Plan to **Agent Mode**.                                                           |
| 4  | Create first custom agent        | Create `QARequirementGenerator` at repository level.                                              |
| 5  | Define requirement rules         | Paste predefined structured requirement prompt (format, naming, storage rules, quality criteria). |
| 6  | Create second custom agent       | Create `QATestCaseGenerator`.                                                                     |
| 7  | Define testing rules             | Paste predefined prompt defining test case format and input path.                                 |
| 8  | Provide raw requirement          | Paste requirement in chat or reference file.                                                      |
| 9  | Clarify ambiguities              | Answer AI clarification questions.                                                                |
| 10 | Generate structured requirements | Agent creates Markdown files under `docs/requirements/`.                                          |
| 11 | Trigger handoff                  | Use handoff instruction to switch to `QATestCaseGenerator`.                                       |
| 12 | Generate manual test cases       | Agent creates files under `docs/test-cases/`.                                                     |
| 13 | Review outputs                   | Human validates requirements and test cases.                                                      |
| 14 | Version & maintain               | Commit files to repository; rerun when requirements change.                                       |

---

## Prompt & Configuration. Agent Definitions

### 1️⃣ QARequirementGenerator

**Purpose**:
Transform ambiguous or high-level requirements into structured, traceable, and testable specifications.

**Responsibilities**
* Assign unique requirement IDs.
* Apply predefined format.
* Define:

  * Description
  * Preconditions
  * Acceptance criteria
  * Negative scenarios
  * Business rules
* Store files in repository.
* Ask clarification questions when needed.
* Trigger handoff to Test Agent.

---

### 2️⃣ QATestCaseGenerator

**Purpose**:
Generate standardized manual test cases from structured requirements.

**Responsibilities**
* Read requirement files from `docs/requirements/`.
* Generate comprehensive test cases.
* Include:

  * Preconditions
  * Test data
  * Steps
  * Expected results
* Cover:

  * Positive scenarios
  * Negative scenarios
  * Edge cases
* Store results under `docs/test-cases/`.

---

## 5. Quality Checks (Human-in-the-Loop)

### Always check
* Requirements are clear, complete, and unambiguous.
* Each requirement is uniquely identified.
* Acceptance criteria are measurable and testable.
* Test cases fully cover:

  * Functional flows
  * Negative scenarios
  * Edge cases
* Traceability between requirement and test case is preserved.

### Reject / re-run if
* AI introduces assumptions not validated.
* Requirements remain ambiguous.
* Test cases are too generic.
* Coverage gaps are detected.

### Human responsibilities
* Validate requirement correctness.
* Ensure alignment with business intent.
* Review and approve test cases before execution.
* Maintain governance and repository versioning.

---

## 6. Risk & Security

### Main risks
* Over-reliance on AI output without critical thinking.
* Poor-quality results if input requirements are unclear.
* Reduced analytical skills if AI suggestions are blindly accepted.
* Traceability gaps if versioning is not enforced.

### Key rules
* AI supports professional judgment — it does not replace it.
* Always perform human review before using artifacts.
* Maintain repository-level version control.
* Follow your organization's AI usage policy.
* Use approved licenses when handling sensitive information.

---

## 7. Key Takeaways
* AI does not replace the QA engineer.
* It accelerates productivity and enforces standardization.
* Quality comes from clear rules, not from the tool itself.
* Custom agents ensure consistency across teams.
* Governance and human validation are mandatory.

When properly implemented, AI becomes a **force multiplier for quality**, not a risk to it.

---

