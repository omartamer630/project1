# Shift-Left Security: Parallel Unit Testing & SAST in GitHub Actions

## _#week_six - Static Application Security Testing (SAST) & Parallel CI Fan-Out_
<br>

**_duration: 1 week_**
<br><br>

ForgTech company wants to test your ability to shift security left by analyzing application source code statically alongside unit tests before any Docker image is built. This will help you build a good reputation.

Continuing from the [Week Five lab](../../05-ci-image-scan/lab/TASK.md), the ForgTech Veterinary Services Platform team now catches OS and dependency CVEs with Trivy before pushing Docker images. However, container scanning happens *after* building the image and cannot detect custom source-code vulnerabilities _i.e. SQL injection, XSS, insecure cryptography, or unsafe input handling_ written inside `app/src/`. Furthermore, running code analysis sequentially after unit tests would slow down developer feedback on pull requests.

Therefore, you are requested to extend the Week Five pipeline by adding a **SAST** stage running **in parallel** with unit tests (`get code → [unit test ‖ SAST] → build docker → scan image → push`) with the following requirement specifications:

1. Create a new workflow at `.github/workflows/06-ci-sast-scan.yml` extending the Week Five pipeline, and switch `.github/workflows/05-ci-image-scan.yml` to `workflow_dispatch:` only.
2. **Parallel quality & security fan-out**: Define `unit-test` and `sast` as independent jobs with no `needs:` dependency between them so both execute concurrently on every `push` and `pull_request`:
   - `unit-test`: Checks out the repo, sets up Java 25 with Maven cache, and runs `./mvnw test` inside `app/`.
   - `sast`: Analyzes the Spring PetClinic Java source code in `app/` using a dedicated SAST tool _i.e. **GitHub CodeQL** (`github/codeql-action`), **SonarCloud**, or **Semgrep**._
3. **Fan-in gate before container build**: Configure the Docker build/scan/push pipeline with `needs: [unit-test, sast]` so no Docker image is built, scanned, or pushed unless **both** unit tests and SAST pass.
4. **Preserve Week Five container security**: Keep multi-stage Docker image building, Trivy image vulnerability scanning (`HIGH`/`CRITICAL` gate), and conditional commit-SHA image publishing on `push` to `main`.
5. **Actionable developer feedback**: Publish SAST findings to GitHub **Security → Code scanning** (SARIF), SonarCloud PR decoration, or a workflow job summary so developers can trace exact file paths and line numbers.

After adding parallel SAST scanning, test and verify the pipeline as follows:

1. **Parallel execution verified**: Trigger a workflow run and inspect the GitHub Actions job graph to confirm `unit-test` and `sast` run simultaneously, and downstream build/scan/push jobs wait until both succeed.
2. **SAST gate blocks insecure code**: On a temporary test branch/PR, introduce a deliberately insecure Java pattern _i.e. raw SQL string concatenation, weak hash (`MD5`), or unsafe redirect_ that still passes unit tests; confirm `unit-test` passes while `sast` flags the vulnerability and blocks the Docker build and push.
3. **End-to-end clean pipeline**: Revert the test vulnerability, merge to `main`, and verify the complete pipeline (`unit-test` ‖ `sast` → `build docker` → `scan image` → `push`) passes and publishes the image.
4. **Feedback-loop timing**: Compare total CI runtime with `unit-test` and `sast` running in parallel against their combined sequential duration.
<br><br>

Use GitHub Actions, your chosen SAST engine (CodeQL, SonarCloud, or Semgrep), Docker Buildx, and Trivy to deliver the setup and consider the below requirements specifications:

1. Scope `permissions:` at the job level _i.e. grant `security-events: write` only to jobs that upload SARIF results, never globally across the whole workflow._
2. Store any external SAST tokens _i.e. `SONAR_TOKEN`_ exclusively in GitHub Repository Secrets—never in source files or workflow YAML.
3. Configure SAST to analyze the Java codebase under `app/` cleanly without scanning unrelated docs or build artifacts.
4. Delete any temporary vulnerable test branch or commit after verifying the SAST gate.
<br><br>

**Bonus**

1. Build an Architecture diagram showing the parallel fan-out (`unit-test` ‖ `sast`), the fan-in gate (`needs: [unit-test, sast]`), Trivy container scanning, and registry publishing.
2. Build a personal document consisting of what you learn with deep details and resources _i.e. comparing SAST (CodeQL/SonarCloud/Semgrep) vs. SCA/container scanning (Trivy) vs. DAST, shift-left security benefits, and how parallel jobs optimize CI duration, to assist you to get back and refresh your knowledge later._
3. Add a **secret scanning** job (e.g., **Gitleaks** or **TruffleHog**) as a third parallel pre-build check so leaked API keys or passwords fail the PR immediately.
4. Refactor repeated build/test/scan steps into a GitHub Actions **reusable workflow** (`on: workflow_call`) so future pipelines can call them cleanly without copy-pasting YAML.
<br><br>

### **References:**

- [Previous lab - Week Five Container Image Vulnerability Scanning](../../05-ci-image-scan/lab/TASK.md)
- [GitHub Docs: Code scanning with CodeQL](https://docs.github.com/en/code-security/code-scanning/introduction-to-code-scanning/about-code-scanning-with-codeql)
- [GitHub Docs: CodeQL Action (`github/codeql-action`)](https://github.com/github/codeql-action)
- [Semgrep in GitHub Actions](https://semgrep.dev/docs/semgrep-ci/sample-ci-configs/#github-actions)
- [SonarCloud GitHub Action](https://docs.sonarsource.com/sonarqube-cloud/advanced-setup/ci-based-analysis/github-actions-for-sonarcloud/)
- [GitHub Actions: Using `needs` to create job dependencies](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-jobs#defining-prerequisite-jobs)
- [GitHub Actions: Reusing workflows](https://docs.github.com/en/actions/how-tos/reuse-automations/reuse-workflows)
