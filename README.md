# Early SDD with GitHub Copilot Agents

> **Dummy example from my first steps with Spec-Driven Development (SDD).**
> Built in **February 2026** (playbook dated 2026-02-15) as an early experiment with custom agents. It is a small, simplified demo, not a production-ready framework, and the sample requirement in `examples/` is made up. I'm publishing it as-is to show where my work with SDD and AI agents started.

Two chained **GitHub Copilot custom agents** that turn vague, high-level requirements into structured, traceable specifications and then into manual test cases, all stored as Markdown in your repository.

```
raw requirement ──► QARequirementGenerator ──► docs/requirements/REQ-001.md
                                │ handoff
                                ▼
                    QATestCaseGenerator ──► docs/test-cases/REQ-001.testcases.md
```

- **QARequirementGenerator**: asks clarifying questions, assigns sequential IDs (`REQ-001`, …) and writes one requirement file each (description, preconditions, acceptance criteria, negative scenarios, business rules, assumptions).
- **QATestCaseGenerator**: reads a requirement and writes positive, negative and edge-case manual tests (`TC-REQ-001-01`, …) with preconditions, test data, steps and expected results, keeping requirement ↔ test traceability.

A human always reviews the output. The agents are an accelerator, not a replacement for QA judgment.

## Requirements

- Visual Studio Code (or compatible IDE)
- GitHub Copilot Chat with **Agent mode** and custom agents support

## Install

Copy the two agent files into your repository:

```
.github/agents/qa-requirement-generator.agent.md
.github/agents/qa-testcase-generator.agent.md
```

## Use

1. Open the repo in VS Code and switch Copilot Chat to **Agent mode**.
2. Select the `QARequirementGenerator` agent and paste your raw requirement (a phrase or a full spec).
3. Answer its clarification questions and confirm the details.
4. Use the **Generate Manual Test Cases** handoff to switch to `QATestCaseGenerator`.
5. Review, correct and commit the generated files.

See [`examples/`](examples) for sample output and the [full playbook](docs/AI-Playbook.md) for scope, roles, quality checks and risks.

## Video

[Walkthrough on YouTube](https://youtu.be/f8eiHzspWtM)

## License

[MIT](LICENSE) © 2026 Idaika Iglesias
