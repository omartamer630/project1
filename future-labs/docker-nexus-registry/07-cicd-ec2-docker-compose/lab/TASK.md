# End-to-End CI/CD: Deploying Spring PetClinic to AWS EC2 with Docker Compose

## _#week_seven - Continuous Delivery to AWS EC2 Using Docker Compose_
<br>

**_duration: 1 week_**
<br><br>

ForgTech company wants to test your ability to close the loop from code commit to live server deployment by adding Continuous Delivery on top of your security-gated CI pipeline. This will help you build a good reputation.

Continuing from the [Week Six lab](../../06-ci-sast-scan/lab/TASK.md), the ForgTech Veterinary Services Platform team now runs parallel unit tests and SAST, builds the multi-stage **Spring PetClinic** image, scans it with Trivy, and pushes immutable commit-SHA tags to the registry. However, shipping a release still requires an engineer to manually SSH into a server, edit the image tag, and run `docker compose up -d`. The team wants an automated **CI/CD** pipeline so every green merge to `main` deploys the tested, scanned release directly to an **AWS EC2** host running the PetClinic + MySQL 9.7 Docker Compose stack from [Week Three](../../03-docker-compose-mysql/lab/TASK.md).

Therefore, you are requested to build a complete **CI/CD** workflow (`get code → [unit test ‖ SAST] → build docker → scan image → push → CD (Docker Compose) → EC2`) with the following requirement specifications:

1. Provision an **AWS EC2** instance (Ubuntu or Amazon Linux) with Docker Engine and Docker Compose v2 installed, and configure its **Security Group** to allow only required inbound traffic _i.e. HTTP (`80` or `8080`) for PetClinic and SSH (`22`) restricted as tightly as possible; never expose MySQL port `3306` publicly._
2. Prepare a deployment `07-cicd-ec2-docker-compose/docker/docker-compose.yml` running `petclinic` and `mysql:9.7` on an internal bridge network with a MySQL healthcheck and persistent `mysql-data` named volume, configured to pull the pre-built registry image via an `${IMAGE_TAG}` variable _i.e. never building from source on EC2._
3. Create `.github/workflows/07-cicd-ec2-docker-compose.yml` combining the full Week Six CI pipeline (`unit-test` ‖ `sast` → `build docker` → `scan image` → `push`) with a **Continuous Delivery job (`deploy`)**, and switch `.github/workflows/06-ci-sast-scan.yml` to `workflow_dispatch:` only.
4. Gate the `deploy` job behind the CI pipeline (`needs: [build-scan-push]`) and restrict execution to `push` events on `main` (plus an optional GitHub `production` **Environment**) _i.e. pull requests must never trigger deployments to EC2._
5. Connect securely from GitHub Actions to EC2 using credentials stored in GitHub Secrets (`EC2_HOST`, `EC2_USER`, `EC2_SSH_KEY`), copy the Compose file to the deployment directory (preserving the server's local `.env` file), authenticate to the container registry if private, pull the exact newly published `sha-<short-sha>` image tag, and deploy with `IMAGE_TAG=<sha> docker compose up -d --remove-orphans`.
6. Add a post-deployment **health smoke test** in the `deploy` job that polls `http://<EC2_HOST>:8080/actuator/health` (with retries/timeout) and fails the deployment job if the application does not return `UP`.

After completing the CI/CD setup, test and verify the end-to-end delivery flow as follows:

1. **Automated end-to-end release**: Make a small, verifiable change under `app/`, push/merge to `main`, and verify the entire pipeline (`unit-test` ‖ `sast` → `build` → `scan` → `push` → `deploy`) runs automatically and updates the live EC2 instance without manual SSH steps.
2. **Live availability & data persistence**: Confirm `http://<EC2_PUBLIC_IP>:8080/actuator/health` returns `UP`, add a pet owner in the web UI, trigger a second CI/CD deployment, and verify the new image tag is running while the owner record still persists in MySQL.
3. **CI gates protect production**: Confirm that a failing unit test, SAST finding, or Trivy failure on a branch/PR stops the pipeline before `push` and `deploy`, leaving the running EC2 stack completely unaffected.
4. **Rollback verification**: Redeploy a previous commit-SHA image tag (via a `workflow_dispatch` input or on EC2) and confirm the earlier release starts cleanly and passes `/actuator/health`.
<br><br>

Use GitHub Actions, Docker Compose v2, and AWS EC2 to deliver the setup and consider the below requirements specifications:

1. Keep production `.env` secrets directly on the EC2 host (with restricted file permissions `chmod 600`)—never commit `.env` files, `.pem` private keys, or AWS credentials to Git.
2. Ensure the EC2 host contains only deployment files (`docker-compose.yml`, `.env`) and pulled immutable images—never clone the full source repo or run Maven builds on the server.
3. Prune unused old Docker images on EC2 (`docker image prune -f`) after successful rollouts so the instance disk does not fill up over time.
4. Stop or terminate the EC2 instance (and clean up elastic IPs/security groups) once verification is complete to avoid unexpected AWS billing.
<br><br>

**Bonus**

1. Build an Architecture diagram of the full end-to-end CI/CD flow _i.e. GitHub repository, parallel CI jobs, Trivy scan, container registry, GitHub Actions CD runner, AWS EC2 Security Group boundary, and the PetClinic + MySQL Compose stack._
2. Build a personal document consisting of what you learn with deep details and resources _i.e. Continuous Delivery vs. Continuous Deployment, SSH vs. SSM deployment security, rollback strategies with immutable SHA tags, and downtime trade-offs of `docker compose up -d`, to assist you to get back and refresh your knowledge later._
3. Eliminate inbound SSH port `22` completely by deploying through **AWS Systems Manager (SSM) Run Command** using **GitHub OIDC (`aws-actions/configure-aws-credentials`)** so no SSH keys or static AWS access keys are stored in GitHub Secrets.
4. Place an **Nginx** reverse proxy container in front of PetClinic on EC2 (serving on port `80`/`443` while keeping `8080` internal) and add a **GitHub Environment manual approval gate** before the `deploy` job runs.
<br><br>

### **References:**

- [Previous lab - Week Six Parallel Unit Testing & SAST](../../06-ci-sast-scan/lab/TASK.md)
- [Week Three - Docker Compose & Persistent MySQL](../../03-docker-compose-mysql/lab/TASK.md)
- [GitHub Actions: Deploying with Environments](https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/manage-environments)
- [GitHub Actions: OpenID Connect (OIDC) with AWS](https://docs.github.com/en/actions/how-tos/security-for-github-actions/security-hardening-your-deployments/configuring-openid-connect-in-amazon-web-services)
- [AWS EC2 User Guide](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html)
- [AWS Systems Manager Run Command](https://docs.aws.amazon.com/systems-manager/latest/userguide/run-command.html)
- [Docker Compose CLI: `docker compose up`](https://docs.docker.com/reference/cli/docker/compose/up/)
- [Spring Boot Actuator Health Endpoint](https://docs.spring.io/spring-boot/reference/actuator/endpoints.html#actuator.endpoints.health)
