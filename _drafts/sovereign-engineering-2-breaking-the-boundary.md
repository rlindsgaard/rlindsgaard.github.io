Article 2: Breaking the Boundary -- Scaffolding the Bounded Repositories

In Article 1, we established a working ATDD loop in a single repository. While this allowed us to master the "Double Loop" of development, it contained a hidden flaw: lack of physical boundaries.

When your specifications and your implementation live in the same repository, it is incredibly easy to accidentally (or intentionally) "cheat." A developer--or more commonly, an AI agent--might write a test that imports an internal database utility or checks a private class state to verify a requirement. This is called "white-box testing." While it feels efficient, it creates brittle tests and fails the core goal of ATDD: validating that the product works from the user’s perspective.

In this article, we move to the Bounded Repository Strategy. We will split the project into two separate repositories: one to act as the Judge (the Specification) and one to act as the Defendant (the Application).
🌟 The Concept: The Judge vs. The Defendant

The Bounded Repository model is based on the idea that the "Truth" should be physically isolated from the "Implementation."

The Specification Repo (project-specs): This is the Sovereign. It contains the Gherkin features and the Glue Layer. It is the only place where the "definition of done" lives. It doesn’t care how the app is written; it only cares that the app behaves correctly.

The Application Repo (project-app): This is the Implementation. It contains the source code and unit tests. It is "defended" by the Spec Repo; it cannot be merged into its main branch until the Judge provides a "Green" signal.

By splitting the repos, we enforce a strict black-box boundary. The Spec Repo can only interact with the App Repo via its public interface (API or UI). If a test fails, the developer cannot "fix" the test by changing the spec; they must fix the application.
📚 Foundational Knowledge: Black-Box Testing & Repository Dispatch

If you are already familiar with the "Black-Box" principle and GitHub’s Repository Dispatch events, you can proceed directly to Constraints & Cultural Shift or the Build Guide.
1. The Black-Box Principle

In black-box testing, the tester has no knowledge of the internal workings of the system. They provide an input and check the output.

White-Box: "I’ll check if the User table has a record with is_verified=True." (Fragile; if you rename the table, the test breaks).

Black-Box: "I’ll send a GET request to /profile and check if the page says ‘Verified’." (Robust; as long as the user sees the message, the test passes).
2. Repository Dispatch (The Handshake)

Since our repos are separate, they need a way to communicate. GitHub provides a feature called Repository Dispatch.

The App Repo sends a "webhook" (a signal) to the Spec Repo saying: "I have a new version of the code at this URL. Please judge it."

The Spec Repo runs its tests and then uses the GitHub Statuses API to post a "success" or "failure" mark back onto the specific commit in the App Repo.
⚙️ Constraints & Cultural Shift
Technical Constraints

Security: You cannot use the default GITHUB_TOKEN for cross-repo communication. You must use a Personal Access Token (PAT) with repo scope.

Latency: The feedback loop is now asynchronous. You push code → wait for the trigger → wait for the Spec Repo to run → receive the status.

Infrastructure: You need a way to deploy the app to a temporary URL (e.g., a staging environment) so the Spec Repo has something to test.
Cultural Constraints

The "Friction" Acceptance: This model introduces friction. The "Sovereign" approach prioritizes rigor over velocity. You must accept that a "Merge" is no longer a simple click, but a verified event.

Separation of Concerns: Developers must stop thinking about "fixing the test" and start thinking about "satisfying the specification."

Trust in the Judge: The team must agree that the Spec Repo is the final authority. If the Spec Repo says "Fail," the code is wrong--regardless of what the unit tests say.
🛠️ The Build Guide: Step-by-Step Scaffolding

We will split our single repository into two. If you are using an AI agent to facilitate this, use these prompts in sequence.
Step 1: The Physical Split

Prompt:

"I am moving from a single-repo to a bounded-repo architecture. Please help me split my current project into two separate repositories: project-specs and project-app.

For project-specs (The Judge), move and scaffold:

All .feature files and the Glue Layer (tests/acceptance/steps/).

The pyproject.toml (include pytest, pytest-bdd, playwright).

A new /config folder for environment URLs.

For project-app (The Defendant), move and scaffold:

The src/ directory and tests/unit/ directory.

The pyproject.toml (application dependencies only).

The Dockerfile and environment configuration.

Please provide a set of commands to perform this migration while preserving the git history of the source files."
Step 2: The Security Layer (PATs)

Manual Action:

Create a GitHub Personal Access Token (PAT) with repo scope.

Add this token as a GitHub Secret in both repositories under the name SPEC_REPO_PAT.
Step 3: The App Repo Trigger (The Signal)

Prompt:

"In the project-app repository, create a GitHub Action workflow at .github/workflows/deploy_and_trigger.yml. This workflow should:

Trigger on every push to main or a Pull Request.

Deploy the application to a temporary staging URL (for this example, simulate this by outputting a dummy URL).

Use a curl command to send a repository_dispatch event to the project-specs repo.

The event type should be run-acceptance-tests and the client_payload must include the app_url and the commit_sha.

Use the SPEC_REPO_PAT secret for authorization."
Step 4: The Spec Repo Judge (The Verdict)

Prompt:

"In the project-specs repository, create a GitHub Action workflow at .github/workflows/acceptance_suite.yml. This workflow should:

Trigger on the repository_dispatch event of type run-acceptance-tests.

Extract the app_url and commit_sha from the client_payload.

Install the test dependencies and Playwright.

Run the black-box tests against the provided app_url.

Use the GitHub Statuses API to post a ‘success’ or ‘failure’ status back to the project-app repository for the specific commit_sha using the SPEC_REPO_PAT secret."
Step 5: The Merge Gate (Enforcement)

Prompt:

"Guide me through the GitHub UI settings to ensure that the project-app repository cannot be merged into main unless the ATDD/Acceptance-Suite status check from the Spec Repo has passed. Provide the exact path in the Branch Protection rules."
✅ Validation: Testing the Boundary

To verify your bounded architecture, attempt the following "Cheat Test":

The Setup: In the project-app repo, introduce a bug that breaks the "Password Reset" logic but keep the unit tests passing.

The Push: Push the change and open a PR.

The Observation: Notice that the project-app unit tests pass (Green), but the project-specs repo triggers a failure (Red).

The Verdict: Verify that the PR in the App Repo is blocked and cannot be merged. You have successfully implemented the Sovereign Gate.
🗺️ Series Navigation: Where am I?

You have just completed Stage 2: Breaking the Boundary.

What we did: We moved from a single project to a "Judge and Defendant" architecture. We established a physical boundary that prevents white-box leakage and enforced a merge gate via cross-repo handshakes.

The Problem: We are still using a "Contributor Model." The agent pushes code, waits for the judge, fails, and pushes again. This creates a messy Git history and slow feedback cycles.

Next Step: In Article 3, we will evolve the agent from a "Contributor" to a "Component" of the pipeline. We will build the Ephemeral Sandbox and the Orchestrated Implementation Loop, moving from reactive PRs to "Golden Commits."