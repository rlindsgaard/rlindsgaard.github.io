Article 1: The Foundations -- Scaffolding the Single-Repo ATDD Base

Welcome to the first installment of the Sovereign Engineering series. In this article, we are moving from a "hope-based" development model to a "proof-based" one. We begin by building the foundation: a professional, production-ready green-field project using Acceptance Test-Driven Development (ATDD).

Before we touch a single line of code, we must establish the infrastructure that allows an AI agent (or a human) to operate with rigor. We will start with a Single-Repository approach--the most accessible entry point--where our specifications and our application live side-by-side.
🏗️ The Architectural Blueprint: The Double Loop

In a standard TDD workflow, you write a test, write a function, and repeat. ATDD evolves this into a Double Loop.

The Outer Loop (Acceptance): We define a business goal in plain language (Gherkin). We write a "Black Box" test that fails because the feature doesn’t exist. This is the Sovereign Truth.

The Inner Loop (TDD): To make the outer test pass, we enter the TDD cycle--writing small unit tests and implementation code.

To achieve this, we organize the project into four layers of abstraction:

The Business Layer: The high-level requirement.

The Scenario Layer: The Gherkin .feature files (Given/When/Then).

The Glue Layer: The "Step Definitions" that translate Gherkin into executable code.

The Implementation Layer: The actual application logic.
🛠️ Step 1: Scaffolding the Environment

We will use Python, Pytest-BDD (for Gherkin support), and Playwright (for black-box API/UI testing).

If you are using an AI agent to set this up, provide the following prompt to start from a blank directory.
🚀 Scaffolding Prompt #1: Project Structure

"I am starting a green-field project. I need you to scaffold a professional Python project structure for an ATDD workflow. Please create the following directory structure and files:

/project-root
├── .gitignore (Standard Python)
├── pyproject.toml (Using Poetry or pip, include pytest, pytest-bdd, playwright, and pytest-asyncio)
├── README.md
├── src/ (Application source code)
│   └── app/ (Package directory)
├── tests/
│   ├── unit/ (For TDD inner-loop tests)
│   └── acceptance/ (The ATDD outer-loop)
│       ├── features/ (Gherkin .feature files)
│       └── steps/ (The Glue Layer/Step definitions)
└── config/ (Environment variables and settings)

Please provide the content for pyproject.toml and a basic __init__.py in the necessary directories. Ensure the structure is clean and follows PEP 8 standards."
⚙️ Step 2: Pipeline Zero (CI/CD)

A "Sovereign" system is only as good as its enforcement. We need a pipeline that runs every time code is pushed to ensure the "Truth" (the tests) is still valid.
🚀 Scaffolding Prompt #2: GitHub Actions Pipeline

"Now that the project structure is set, create a GitHub Actions workflow file at .github/workflows/pipeline.yml. This pipeline should:

Trigger on every push to main and all pull requests.

Set up the Python environment.

Install dependencies from pyproject.toml.

Install Playwright browsers.

Run all tests in the tests/ directory.

Fail the build if any test fails.

Ensure the workflow is optimized for speed using caching for pip dependencies."
🔄 Step 3: The Agentic Implementation Loop

Now we implement our first feature: "User Password Reset via Email." We will guide the agent through the Double Loop.
🚀 Prompt #3: Defining the Scenarios (The Outer Loop)

"We are implementing the ‘Password Reset’ feature. The user should enter their email, receive a secure token, and set a new password. The token must expire after 1 hour.

Act as a Product Owner and QA Architect. Please write 3-5 acceptance scenarios in Gherkin format (Given/When/Then) that cover the happy path and critical edge cases (e.g., expired tokens). Save these into tests/acceptance/features/password_reset.feature."
🚀 Prompt #4: Building the Glue Layer (The Translator)

"Now, act as a QA Automation Engineer. Look at the password_reset.feature file. Using pytest-bdd and Playwright, write the Glue Layer in tests/acceptance/steps/test_password_reset.py.

Do NOT implement the application logic yet. Create the step definitions such that they make requests to a hypothetical API (e.g., POST /request-reset). Since the API does not exist, these tests SHOULD fail immediately. This is our source of truth."
🚀 Prompt #5: The TDD Inner Loop (The Implementation)

"Your goal is to make the acceptance tests pass. You must now enter the TDD inner loop:

Read the failing acceptance tests.

Write the minimum implementation code in src/app/ to satisfy the first failing scenario.

Write a corresponding unit test in tests/unit/ to verify the logic.

Repeat this process--Iterate → Test → Fix--until all scenarios in password_reset.feature pass.

Provide a summary of the files created and the logic implemented once the tests are green."
✅ Step 4: Validation

To verify your setup, run the following command in your terminal:
Shell

1
pytest tests/acceptance

The Definition of Success:

The tests run without import errors.

All scenarios in the .feature file are marked as PASSED.

The src/app/ contains logic that was driven directly by the requirements.
💡 Pro-Tips & Pitfalls
⚠️ The "White-Box" Temptation

One of the most common mistakes in Article 1 is writing "White-Box" tests in the Glue Layer.

WRONG: assert db.query("SELECT * FROM tokens").count() == 1 (This tests the DB, not the behavior).

RIGHT: assert response.status_code == 200 (This tests the observable behavior).
Keep your Glue Layer strictly black-box.
🛠️ Handling Flaky Tests

If you are testing a UI with Playwright, you will encounter "flakiness" (tests failing due to timing).

Tip: Use expect(locator).to_be_visible() instead of hard sleep() calls. The Glue Layer should be as stable as possible so the agent doesn’t hallucinate bugs that are actually just timing issues.
🤖 Agent Drift

If the agent starts changing the Gherkin scenarios to match its bugs, stop it immediately. The .feature files are Sovereign. The code must change to match the spec; the spec must never change to match the code.

You have now scaffolded the foundations of a Sovereign project. You have a project structure, a CI/CD pipeline, and a working ATDD loop. However, because everything is in one repo, it is too easy for an agent (or a human) to "cheat" by accessing internal application states.

In Article 2, we will break the boundary and move to the Bounded Repository strategy to enforce a strict "Judge vs. Defendant" architecture.