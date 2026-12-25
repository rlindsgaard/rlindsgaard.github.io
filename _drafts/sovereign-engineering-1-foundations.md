Article 1: The Foundations -- Scaffolding the Single-Repo ATDD Base

Welcome to the first installment of the Sovereign Engineering series. In this article, we are moving from a "hope-based" development model to a "proof-based" one. We begin by building the foundation: a professional, production-ready green-field project using Acceptance Test-Driven Development (ATDD).

We will start with a Single-Repository approach. This is the most accessible entry point, where your requirements, your tests, and your application code live side-by-side. While later articles will introduce more rigorous boundaries, this stage is where you master the "Double Loop" of development.
🌟 The Concept: What is ATDD?

In traditional development, we often write code and then write tests to see if it works. Acceptance Test-Driven Development (ATDD) flips this.

ATDD is a practice where the "blueprint"--the acceptance criteria--is written as a set of automated tests before any code is written. These tests define exactly what a feature must do to be considered "done." If the tests pass, the feature is complete. If they don’t, the implementation is insufficient.
📚 Foundational Knowledge: TDD, ATDD, and the Double Loop

For those already seasoned in TDD and Gherkin, this section serves as a quick alignment on the terminology used throughout the series; feel free to proceed directly to the Constraints & Cultural Shift or the Build Guide.
1. Test-Driven Development (TDD)

TDD is a developer-centric process focused on implementation. It follows a strict Red → Green → Refactor cycle:

Red: Write a tiny test for a tiny piece of logic. Run it. It fails (Red).

Green: Write just enough code to make that test pass (Green).

Refactor: Clean up the code while keeping the test green.
TDD asks: "Am I building the code correctly?"
2. Acceptance Test-Driven Development (ATDD)

ATDD is a business-centric process. It uses Gherkin, a plain-English way of writing scenarios:

Given: The starting state (e.g., "Given the user is logged in").

When: The action taken (e.g., "When they click ‘Reset Password’").

Then: The expected result (e.g., "Then they should receive an email").
ATDD asks: "Am I building the right thing?"
3. The Double Loop

In a professional workflow, these two practices form a Double Loop:

The Outer Loop (ATDD): You write a Gherkin scenario → It fails.

The Inner Loop (TDD): To make that outer test pass, you perform several small TDD cycles (Red → Green → Refactor) to build the necessary logic.

Completion: Once the inner loop is finished, the outer acceptance test finally passes.
⚙️ Constraints & Cultural Shift
Technical Constraints

Tooling: Requires a language with a strong testing ecosystem (we use Python).

Environment: You need a way to run a "black box" test--meaning the test interacts with the app from the outside (via API or UI) rather than calling internal functions.

Overhead: Initial setup is slower because you write the "Judge" before the "Defendant."
Cultural Constraints

The "Shift-Left" Mindset: Testing is no longer the "last step" before release; it is the first step of development.

Accepting Failure: In ATDD, a failing test is not a "bug"; it is a requirement that hasn’t been met yet.

Collaboration: Gherkin files are a shared language. They are meant to be reviewed by both engineers and non-technical stakeholders to ensure the "Truth" is agreed upon before coding begins.
🛠️ The Build Guide: Step-by-Step Scaffolding

We will use Python, Pytest-BDD (for Gherkin), and Playwright (for black-box testing). If you are using an AI agent to set this up, use these prompts in order.
Step 1: Project Structure

Prompt:

"I am starting a green-field project using ATDD. Please scaffold a professional Python project structure. Create the following:

/project-root
├── .gitignore (Standard Python)
├── pyproject.toml (Include pytest, pytest-bdd, playwright, and pytest-asyncio)
├── src/app/ (Application source code)
├── tests/unit/ (For TDD inner-loop tests)
├── tests/acceptance/ (The ATDD outer-loop)
│   ├── features/ (Gherkin .feature files)
│   └── steps/ (The Glue Layer/Step definitions)
└── config/ (Settings)

Please provide the pyproject.toml content and ensure the directory structure follows PEP 8."
Step 2: Pipeline Zero (The Safety Net)

Prompt:

"Create a GitHub Actions workflow at .github/workflows/pipeline.yml. This pipeline should:

Trigger on every push to main and all pull requests.

Install Python and the dependencies from pyproject.toml.

Install Playwright browsers.

Run all tests in the tests/ directory.

Fail the build if any test fails."
Step 3: The "Outer Loop" (The Requirement)

Prompt:

"We are implementing a ‘Password Reset’ feature. The user enters their email, receives a token, and sets a new password. The token must expire after 1 hour.

Act as a QA Architect. Write 3-5 acceptance scenarios in Gherkin format (Given/When/Then) that cover the happy path and a few edge cases (e.g., expired tokens). Save these into tests/acceptance/features/password_reset.feature."
Step 4: The "Glue Layer" (The Translator)

Prompt:

"Now, act as a QA Automation Engineer. Look at the password_reset.feature file. Using pytest-bdd and Playwright, write the Glue Layer in tests/acceptance/steps/test_password_reset.py.

Do NOT implement the application logic yet. Create the step definitions so they make requests to a hypothetical API (e.g., POST /request-reset). Since the API doesn’t exist, these tests SHOULD fail. This is our source of truth."
Step 5: The "Inner Loop" (Implementation)

Prompt:

"Your goal is to make the acceptance tests pass. Use the TDD inner loop:

Read the failing acceptance tests.

Write the minimum code in src/app/ to satisfy the first failing scenario.

Write a unit test in tests/unit/ to verify that specific logic.

Repeat until all scenarios in password_reset.feature pass.

Provide a summary of the files created and the logic implemented."
✅ Validation: How to know it’s working

Run the following command in your terminal:
Shell

1
pytest tests/acceptance

Success looks like this:

The tests run without import errors.

All scenarios in the .feature file are marked as PASSED.

Your src/app/ contains logic that was driven directly by the requirements, not guessed.
🗺️ Series Navigation: Where am I?

You have just completed Stage 1: The Foundations.

What we did: We set up a project where the requirements (Gherkin) drive the code. We learned the "Double Loop" and built a basic CI/CD pipeline.

The Problem: Because everything is in one repo, it’s too easy to "cheat" by writing tests that access the database directly instead of behaving like a real user.

Next Step: In Article 2, we will move to the Bounded Repository Strategy, where we physically split the project into a "Judge" repo and a "Defendant" repo to enforce strict black-box testing.
