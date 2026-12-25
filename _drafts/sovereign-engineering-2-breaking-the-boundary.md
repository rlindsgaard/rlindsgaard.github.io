Article 2: Breaking the Boundary -- Scaffolding the Bounded Repositories

In Article 1, we established a working ATDD loop in a single repository. While functional, this setup has a critical flaw: the lack of physical boundaries. When the specifications and the implementation live in the same repo, it is far too easy for a developer--or an AI agent--to "cheat" by writing tests that peek into the database or import internal application classes.

To achieve true Sovereign Engineering, we must move to a Bounded Repository Strategy. We will transform our project into a "Judge and Defendant" architecture, where the Specification Repo (the Judge) is physically isolated from the Application Repo (the Defendant).
🏗️ The Architectural Blueprint: The Judge vs. The Defendant

In this model, the two repositories have entirely different purposes and different levels of authority.

The Specification Repo (project-specs): This is the Sovereign. It contains the Gherkin features, the Glue Layer, and the test runner. It does not know how the app is written; it only knows how the app should behave.

The Application Repo (project-app): This is the Implementation. It contains the source code and unit tests. It is "defended" by the Spec Repo; it cannot be merged into main until the Judge provides a "Green" signal.

The Handshake: Since they are separate, we use Repository Dispatch events. The App Repo "pokes" the Spec Repo via a webhook, and the Spec Repo "reports back" via the GitHub Status API.
🛠️ Step 1: The Physical Split

We will now split our single repository into two. If you are using an agent, use the following prompt to organize the migration.
🚀 Scaffolding Prompt #1: The Repository Split

"I am moving from a single-repo to a bounded-repo architecture. I need you to help me split my current project into two separate repositories: project-specs and project-app.

For project-specs (The Judge), move and scaffold:

All .feature files.

The Glue Layer (tests/acceptance/steps/).

The pyproject.toml (include pytest, pytest-bdd, playwright).

A new /config folder for environment URLs (e.g., staging.yaml).

For project-app (The Defendant), move and scaffold:

The src/ directory.

The tests/unit/ directory.

The pyproject.toml (app dependencies only).

The Dockerfile and environment config.

Please provide a shell script or a set of commands to perform this migration while preserving the git history of the source files."
🔐 Step 2: The Security Layer (PATs and Secrets)

Because these repos need to talk to each other, a standard GITHUB_TOKEN will not work (it is scoped to a single repo). You must use a Personal Access Token (PAT).

Manual Setup Requirement:

Create a PAT with repo scope in your GitHub account.

Add this PAT as a Secret in BOTH repositories under the name SPEC_REPO_PAT.
⚙️ Step 3: Implementing the Handshake Pipeline

Now we build the "Sovereign Handshake." The App Repo must notify the Spec Repo whenever a new build is ready for judgment.
🚀 Scaffolding Prompt #2: The App Repo Trigger

"In the project-app repository, create a GitHub Action workflow at .github/workflows/deploy_and_trigger.yml. This workflow should:

Trigger on every push to main or a Pull Request.

Deploy the application to a temporary staging URL (for this example, simulate this by outputting a dummy URL like https://staging-sha.example.com).

Use a curl command to send a repository_dispatch event to the project-specs repo.

The event type should be run-acceptance-tests and the client_payload must include the app_url and the commit_sha.

Use the SPEC_REPO_PAT secret for authorization."
🚀 Scaffolding Prompt #3: The Spec Repo Judge

"In the project-specs repository, create a GitHub Action workflow at .github/workflows/acceptance_suite.yml. This workflow should:

Trigger on the repository_dispatch event of type run-acceptance-tests.

Extract the app_url and commit_sha from the client_payload.

Install the test dependencies and Playwright.

Run the black-box tests against the provided app_url.

Regardless of the result, use the GitHub Statuses API to post a ‘success’ or ‘failure’ status back to the project-app repository for the specific commit_sha.

Use the SPEC_REPO_PAT secret for authorization."
🛡️ Step 4: The Merge Gate (Enforcement)

The physical split is useless if the human can still merge the App Repo without the tests passing. We must turn the Spec Repo’s signal into a Required Status Check.

Setup Steps:

Go to the project-app repository settings.

Navigate to Branches → Branch protection rules.

Enable ‘Require status checks to pass before merging’.

Search for the status check named ATDD/Acceptance-Suite (or whatever context you named in the Spec Repo’s status API call) and select it.

Now, the "Sovereignty" is complete. The App Repo is physically incapable of merging into main unless the Spec Repo has explicitly given its approval.
✅ Step 5: Validation

To verify your bounded architecture, perform the following "Stress Test":

The Happy Path: Push a valid change to the App Repo → Observe the trigger → Observe the Spec Repo running tests → Observe the "Green Checkmark" appear on the App PR.

The Cheat Attempt: Try to push a change that breaks the business logic but passes the unit tests.

The Verdict: The App Repo’s unit tests will pass, but the Spec Repo will fail. The PR will be blocked by the Merge Gate.
💡 Pro-Tips & Pitfalls
⚠️ PAT Scope Leakage

Do not use a PAT with "Full Admin" rights for this. Create a specific "Service Account" user or a fine-grained PAT that only has access to these two specific repositories. This prevents a compromise of the App Repo from leading to a full takeover of your organization’s GitHub.
🛠️ Handling "Flaky" Handshakes

Network glitches can occasionally cause the repository_dispatch to fail.

Tip: Implement a "Retry" logic in the App Repo’s trigger workflow. Use a simple loop that attempts the curl command up to 3 times with an exponential backoff if it receives a 5xx error from GitHub.
🤖 The "Sovereignty" Mindset

You will feel a sudden increase in friction. It takes longer to see if a feature works because you have to wait for the cross-repo handshake. This friction is the point. By slowing down the implementation loop and forcing it through a physical boundary, you eliminate the "white-box" temptation and ensure that only truly validated behavior enters your production code.

You have now successfully transitioned from a single project to a Sovereign Architecture. You have a Judge and a Defendant, a secure handshake, and an enforced merge gate.

In Article 3, we will evolve the agent from a "Contributor" who pushes branches into a "Component" of the pipeline. We will build the Ephemeral Sandbox and the Orchestrated Implementation Loop, moving from reactive PRs to "Golden Commits."