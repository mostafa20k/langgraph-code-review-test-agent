# LangGraph Code Review & Test Generation Agent

A modular **LangGraph** project that reviews Python source code, generates `pytest` test cases from review findings, runs the tests, and packages the results into a developer-ready review report.

The project demonstrates an agent workflow for software engineering tasks: code review, test generation, validation, execution, and human-in-the-loop final review.

![LangGraph Code Review Agent Architecture](Architecture.png)

---

## What it does

The workflow acts like a small code-review team:

1. **Load Code Agent** reads the target Python file.
2. **Code Reviewer Agent** inspects the code using AST/static heuristics.
3. **Test Writer Agent** generates `pytest` tests from the review findings.
4. **Test Validator Agent** checks generated test syntax before execution.
5. **Test Runner Agent** writes the test file and runs `pytest`.
6. **Reporter Agent** creates a final developer review packet.

```mermaid
flowchart LR
    A[Load Code] --> B[Code Reviewer Agent]
    B --> C[Test Writer Agent]
    C --> D[Test Validator Agent]
    D -->|valid| E[Test Runner Agent]
    D -->|invalid + retry| C
    E --> F[Reporter Agent]
    F --> G[Developer Final Review]
```

---

## Features

- Modular LangGraph `StateGraph` architecture
- Separate node files for each agent responsibility
- Structured shared state using `TypedDict`
- Conditional routing after test validation
- Retry path for invalid generated tests
- Static review checks for common Python risks
- Automatic `pytest` test generation
- Test execution with stdout/stderr included in the report
- Markdown developer review report
- Human-in-the-loop final review checklist

---

## Project structure

```text
langgraph-code-review-agent/
├── code_review_test_agent.py          # backwards-compatible CLI wrapper
├── code_review_agent/
│   ├── __init__.py
│   ├── cli.py                         # argparse + terminal output
│   ├── constants.py                   # Mermaid diagram/report constants
│   ├── graph.py                       # LangGraph StateGraph assembly
│   ├── routing.py                     # conditional edge logic
│   ├── state.py                       # AgentState, Finding, TestResults types
│   ├── utils.py                       # shared helper functions
│   └── nodes/
│       ├── __init__.py
│       ├── load_code.py               # Load Code Agent
│       ├── reviewer.py                # Code Reviewer Agent
│       ├── test_writer.py             # Test Writer Agent
│       ├── test_validator.py          # Test Validator Agent
│       ├── test_runner.py             # Test Runner Agent
│       └── reporter.py                # Reporter Agent
├── sample_app.py                      # intentionally imperfect target code
├── requirements.txt
├── architecture.mmd
├── sample_terminal_output.txt
├── Architecture.png
└── Terminal_frame.png
```

---

## Requirements

- Python 3.10+
- `langgraph`
- `pytest`

Install dependencies with:

```bash
pip install -r requirements.txt
```

---

## Quick start

Clone the repo:

```bash
git clone https://github.com/YOUR_USERNAME/langgraph-code-review-test-agent.git
cd langgraph-code-review-test-agent
```

Create and activate a virtual environment:

```bash
python -m venv .venv
source .venv/bin/activate
```
Install dependencies:

```bash
pip install -r requirements.txt
```

Run the agent:

```bash
python code_review_test_agent.py --source sample_app.py --output runs/demo --show-report
```

You can also run the package module directly:

```bash
python -m code_review_agent.cli --source sample_app.py --output runs/demo --show-report
```

---

## Example command

```bash
python code_review_test_agent.py --source sample_app.py --output runs/demo --show-report
```

Example terminal flow:

```text
    -Load Code Agent read sample_app.py
    -Code Reviewer Agent produced finding(s)
    -Test Writer Agent generated pytest coverage from review findings
    -Test Validator Agent approved generated tests
    -Test Runner Agent finished pytest
    -Reporter Agent wrote developer packet
```

The run creates:

```text
runs/demo/generated_tests/test_sample_app.py
runs/demo/developer_review_report.md
```

---

## Example target code

The included `sample_app.py` intentionally contains reviewable behavior:

```python
def divide(a, b):
    return a / b


def average(numbers):
    return sum(numbers) / len(numbers)


def slugify(value):
    # TODO: handle punctuation and repeated whitespace
    return value.lower().replace(" ", "-")
```

The agent can detect issues like missing explicit zero-division behavior, empty-list handling, unresolved TODOs, and missing type hints. It then generates tests that make those expectations visible for developer review.

---

## Output report

The generated Markdown report includes:

- Target source file
- Generated test file path
- Pytest status
- Risk score
- Agent workflow diagram
- Review findings
- Generated test cases
- Test execution output
- Developer final review checklist
- Suggested PR comment

The agent prepares evidence; the developer approves the final behavior.

---

## CLI options

```bash
python code_review_test_agent.py --help
```

Available options:

```text
--source         Python file to review. Default: sample_app.py
--output         Directory for generated tests/report. Default: runs/demo
--show-report    Print the full developer report to the terminal
--show-mermaid   Print the workflow Mermaid diagram
```

---

## Safety note

This project generates test cases automatically, but generated tests should always be reviewed by a developer before merging. The tests may encode assumptions about expected behavior that need product or domain confirmation.

