# project1: Frameworks, How to Figure Out the Run Steps, and How to Run It

Repo: https://github.com/omartamer630/project1
Setup: Fedora 44

> [!note]
> These steps come from reading the code and documentation. The app has not been built or run yet.

## 1. Frameworks and tools

The app is **Spring PetClinic**, a veterinary clinic system written in Java. A **framework** is ready-made structure that your code plugs into, so you don't write the basics yourself.

- **Spring Boot 4.2.0:** the base. It configures the app and runs it from one JAR file with a built-in web server.
- **Spring Web MVC:** receives HTTP requests and sends them to controllers.
- **Thymeleaf:** builds HTML pages on the server.
- **Spring Data JPA (Hibernate):** reads and writes database tables as Java objects.
- **Bean Validation:** checks form input.
- **Spring Cache with Caffeine:** keeps the vet list in memory.
- **Actuator:** health and metrics endpoints.
- **Bootstrap and Font Awesome:** page styling.
- **Databases:** H2 (in memory, default), MySQL, PostgreSQL.
- **Testing:** JUnit, Testcontainers, JMeter.
- **Build tools:** Maven or Gradle.

## 2. How to work out the run steps from the code

Use this method on any repo. Run the commands from `project1/app`.

### 1. What language and build tool is it?

```bash
ls -a
```

`pom.xml` means Maven. `build.gradle` means Gradle. Both mean Java or another JVM language. This repo has both.

### 2. Which version does it need, and what does it depend on?

```bash
grep '<java.version>' pom.xml
grep 'spring-boot-starter' pom.xml
```

You get Java 17 and the list of frameworks. A `webmvc` starter means it is a web app. A `data-jpa` starter means it needs a database.

### 3. Where is the entry point?

```bash
grep -rn '@SpringBootApplication' src/main/java
```

The class with this annotation starts the app: `PetClinicApplication`.

### 4. What configuration does it read?

```bash
ls src/main/resources/application*.properties
grep -rn '\${' src/main/resources/application*.properties
```

- Files named `application-<name>.properties` are **profiles**: here `mysql` and `postgres`.
- `${MYSQL_URL:default}` is an environment variable with a default value.
- No `server.port` is set, so the port is Spring Boot's default, **8080**.
- `database=h2` in `application.properties` means it runs with no external database.

### 5. What does the README say?

```bash
grep -nE 'spring-boot:run|bootRun|profiles.active|docker run' README.md
```

This gives the run commands and the MySQL container settings. Check them against the files: this README mentions `docker-compose.yml`, which is not in the repo, and `./mvnw`, which fails because `.mvn/wrapper` is missing.

### The questions to answer

Language and version, build tool, entry point, port, external services, and required variables. Once you have all six, you can run the app and write its Dockerfile.

## 3. How to run it

### Install

Fedora 44 does not package JDK 17 or 21. JDK 25 meets the "17 or newer" requirement.

```bash
sudo dnf install git java-25-openjdk-devel maven
```

For Docker (skip if you already have it):

```bash
sudo dnf config-manager addrepo --from-repofile https://download.docker.com/linux/fedora/docker-ce.repo
sudo dnf install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo systemctl enable --now docker
```

### Build

```bash
git clone https://github.com/omartamer630/project1.git
cd project1/app
mvn -B clean package -DskipTests
```

### Option A: run on H2 (quickest)

```bash
java -jar target/spring-petclinic-4.0.0-SNAPSHOT.jar
```

Open http://localhost:8080. Data is lost when you stop the app.

### Option B: run on MySQL (data is kept)

```bash
sudo docker run -d --name petclinic-mysql \
  -e MYSQL_USER=petclinic -e MYSQL_PASSWORD=petclinic \
  -e MYSQL_ROOT_PASSWORD=root -e MYSQL_DATABASE=petclinic \
  -p 127.0.0.1:3306:3306 \
  -v petclinic-mysql-data:/var/lib/mysql \
  mysql:26.10

sudo docker logs -f petclinic-mysql
```

Wait for `ready for connections` on port 3306, press `Ctrl+C`, then:

```bash
SPRING_PROFILES_ACTIVE=mysql MYSQL_PASS=petclinic \
  java -jar target/spring-petclinic-4.0.0-SNAPSHOT.jar
```

The app reads `MYSQL_PASS`, while the container reads `MYSQL_PASSWORD`. Keep them equal.

### Check it works

```bash
curl -i http://localhost:8080/actuator/health
```

Expect `UP`. Then add an owner in the browser, restart the app, and search for that owner.

### If it fails

- **`Access denied`:** the two passwords differ.
- **`Communications link failure`:** MySQL is not running or not ready.
- **Port 8080 in use:** add `SERVER_PORT=9090` before `java`.
- **Build error:** read the first `[ERROR]` line.

## 4. Before real deployment

- `docker/Dockerfile` is empty. Writing it is the next task.
- All Actuator endpoints are open. Limit them with `MANAGEMENT_ENDPOINTS_WEB_EXPOSURE_INCLUDE=health,info`.
- The sample passwords are for local practice only.

## References

- Repo: https://github.com/omartamer630/project1
- Spring Boot external configuration: https://docs.spring.io/spring-boot/reference/features/external-config.html
- Spring Boot Actuator: https://docs.spring.io/spring-boot/reference/actuator/endpoints.html
- Docker Engine on Fedora: https://docs.docker.com/engine/install/fedora/
- Fedora Java change: https://fedoraproject.org/wiki/Changes/Java25AndNoMoreSystemJdk
