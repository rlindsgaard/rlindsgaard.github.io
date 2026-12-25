Article 3: The Orchestrated Loop -- Building the Ephemeral Sandbox

In Article 2, we established the "Judge and Defendant" architecture. While this enforced a strict black-box boundary, we were still using a Contributor Model: the agent writes code, pushes it to a branch, and waits for the Spec Repo to judge it. This creates "commit noise"--dozens of "trying again" commits--and introduces high latency into the development cycle.

In this article, we move to the Orchestrated Implementation Loop. We are turning the agent from a "Contributor" into a "Component" of the pipeline. Instead of pushing a branch and hoping it works, the agent will iterate in an Ephemeral Sandbox, refining the code until it achieves a 100% pass rate. Only then will it produce a Golden Commit--a single, verified, and professional jump in the codebase.
🌟 The Concept: The "Inner-Inner" Loop

The Orchestrated Loop moves the "trial and error" phase out of the version control system and into a temporary workspace.

In a standard workflow, the cycle is: Code → Push → Test → Fail → Fix.
In the Orchestrated workflow, the cycle is: Sandbox → Agent Iterate → Test → Fail → Agent Fix → Succeed → Push Golden Commit.

By the time a human ever sees a Pull Request, the code has already been "proven" in a sandbox. This transforms the Application Repository from a place of experimentation into a repository of proven artifacts.
📚 Foundational Knowledge: State Machines & Golden Commits

For those already seasoned in State Machine logic and Dockerized ephemeral environments, this section serves as a quick alignment on the terminology used throughout the series; feel free to proceed directly to Constraints & Cultural Shift or the Build Guide.
1. The Sovereign State Machine

The orchestrator doesn’t just run a script; it manages a state machine. The system moves through these states:

Sanding: Cloning the app and spinning up the Docker environment.

Iterating: The agent modifies the code based on the previous failure.

Verifying: The black-box tests are run against the sandbox.

Committing: The final, successful state is pushed to the App Repo.

Failing: If the agent hits a MAX_ITERATIONS limit (e.g., 10 attempts), the loop breaks and alerts a human.
2. The "Golden Commit"

A Golden Commit is an atomic update. Instead of a history that shows the "struggle" (e.g., "fix bug," "try again," "really fix bug"), the history shows only the result. This ensures the Git history remains a record of successful business requirement fulfillment rather than a diary of AI hallucinations.
⚙️ Constraints & Cultural Shift
Technical Constraints

Infrastructure: You need a CI environment capable of running Docker-in-Docker (DinD) or a dedicated "Sovereign Server" that can spin up ephemeral containers.

Resource Consumption: Running a full app stack and an LLM loop in a pipeline is CPU and RAM intensive. You must manage timeouts and resource limits.

Sandbox Fidelity: The sandbox must be a near-perfect mirror of production. If the sandbox has a different database version than production, the agent will produce "Golden Commits" that fail in the real world.
Cultural Constraints

Loss of "Process" Visibility: The "struggle" of the agent is now hidden. Humans no longer see the intermediate failures. This requires a shift in trust--trusting the system’s output over the developer’s process.

The "Wait" Period: Implementation is no longer a series of quick pushes; it is a "batch" process. The developer defines the spec, hits "Run," and waits for the Golden Commit to appear.

Sovereignty of the Spec: The Specification is no longer a guideline; it is the only way the code gets into the repo.
🛠️ The Build Guide: Step-by-Step Scaffolding

We will use Docker for the sandbox and a Python-based Orchestrator in the Spec Repo to drive the loop.
Step 1: The Sandbox Infrastructure

Prompt:

"I need to build an ephemeral sandbox for my agentic workflow. Please create a Dockerfile and a docker-compose.yml file in the project-app repository.

The Dockerfile should:

Use a lightweight Python base image.

Install all dependencies from pyproject.toml.

Expose the application port (e.g., 8080).

The docker-compose.yml should:

Define the app service.

Map the local src/ directory as a volume so the agent can modify code in real-time without rebuilding the image.

Include any necessary infrastructure (e.g., a Postgres database) that the app needs to run.

Provide the full content for both files and a Makefile to start and stop the sandbox."
Step 2: The Sovereign Orchestrator (The Brain)

Prompt:

"I need a Python-based orchestrator script to be placed in the project-specs repository. This script will manage the agent’s implementation loop. Implement a class SovereignOrchestrator with the following logic:

Setup: Clone the project-app repo into a temporary directory and start the Docker sandbox.

The Loop: Implement a while loop that runs for a maximum of MAX_ITERATIONS = 10.

Verification: In each iteration, run the black-box tests from the project-specs repo against the sandbox URL.

Feedback: If the tests fail, capture the failure logs and send them to the agent along with the current code and the Gherkin spec.

Iteration: The agent must return the updated files, which the orchestrator then applies to the sandbox.

Termination: If the tests pass, break the loop and return a ‘SUCCESS’ status.

Please provide the full Python code using subprocess for test execution and git for managing the sandbox."
Step 3: Implementing the Golden Push

Prompt:

"Add a method to the SovereignOrchestrator called deliver_golden_commit. This method should:

Execute only if the loop terminated with ‘SUCCESS’.

Create a new branch in the project-app repository named review/feature-[name].

Commit the verified code from the sandbox to this branch.

Push the branch to GitHub and open a Pull Request.

The commit message must explicitly state: ‘ATDD Verified Golden Commit - Spec Version X’.

Use the SPEC_REPO_PAT secret for authentication."
✅ Validation: Testing the Loop

To verify your orchestrated loop, execute the following "Zero-to-One" test:

Define a New Law: Add a new scenario to a .feature file in the project-specs repo (e.g., "Password must be at least 12 characters").

Run the Brain: Execute the SovereignOrchestrator script.

Observe the Console: You should see the "Inner-Inner" loop in action:

Iteration 1: FAIL → Agent modifying code...

Iteration 2: FAIL → Agent modifying code...

Iteration 3: PASS → Pushing Golden Commit...

The Verdict: Check the project-app repo. You should see one single, clean PR containing the fix, with no "trial-and-error" history.
💡 Pro-Tips & Pitfalls
⚠️ The "Infinite Loop" Trap

AI agents can occasionally get stuck in a loop where they fix one bug but introduce another.

Tip: Never remove the MAX_ITERATIONS limit. If the agent fails 10 times, it is a signal that the Specification is ambiguous or the Glue Layer is broken. The fix is to refine the Gherkin scenario, not to give the agent more attempts.
🛠️ Volume Mapping Latency

In the docker-compose setup, we map the src/ folder as a volume. On some operating systems, volume mounts can be slow.

Tip: For high-performance loops, consider using a "Copy-and-Restart" approach where the orchestrator copies the files into the container and restarts the application process, rather than relying on live-reloading.
🤖 The "Liar" Agent

Occasionally, an agent might try to "cheat" by modifying the test code inside the sandbox to make it pass (instead of modifying the app code).

Sovereign Guard: The orchestrator should mount the project-specs directory as Read-Only inside the sandbox. The agent must only have write access to the src/ directory of the App Repo.
🗺️ Series Navigation: Where am I?

You have just completed Stage 3: The Orchestrated Loop.

What we did: We moved the "struggle" of development into an ephemeral sandbox. We implemented an orchestrator that manages the agent and produces a "Golden Commit," cleaning up the Git history of the Application Repo.

The Problem: We have a "Visibility Paradox." While our history is now pristine, we have lost the record of how the agent arrived at the solution. We don’t know if the agent struggled for 9 iterations and finally "stumbled" into a fix that might be fragile.

Next Step: In Article 4, we will implement the Hybrid Approach. We will add a "Flight Recorder" (the Journal) to capture the agent’s logic without polluting the Git history.
