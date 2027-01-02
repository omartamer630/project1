# project1: Frameworks, How to Figure Out the Run Steps, and How to Run It

Repo: https://github.com/omartamer630/project1
Setup: Fedora 44

> [!note]
> On 2026-12-23 the app was built and started on Fedora with Java 25, using H2. The MySQL steps (Option B) are not tested yet.

## 1. Frameworks and tools

The app is **Spring PetClinic**, a veterinary clinic system written in Java. A **framework** is ready-made structure that your code plugs into, so you don't write the basics yourself.

• **Spring Boot 4.2.0:** the base. It configures the app and runs it from one JAR file with a built-in web server.
• **Spring Web MVC:** receives HTTP requests and sends them to controllers.
• **Thymeleaf:** builds HTML pages on the server.
• **Spring Data JPA (Hibernate):** reads and writes database tables as Java objects.
• **Bean Validation:** checks form input.
• **Spring Cache with Caffeine:** keeps the vet list in memory.
• **Actuator:** health and metrics endpoints.
• **Bootstrap and Font Awesome:** page styling.
• **Databases:** H2 (in memory, default), MySQL, PostgreSQL.
• **Testing:** JUnit, Testcontainers, JMeter.
• **Build tools:** Maven or Gradle.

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

• Files named `application-<name>.properties` are **profiles**: here `mysql` and `postgres`.
• `${MYSQL_URL:default}` is an environment variable with a default value.
• No `server.port` is set, so the port is Spring Boot's default, **8080**.
• `database=h2` in `application.properties` means it runs with no external database.

### 5. What does the README say?

```bash
grep -nE 'spring-boot:run|bootRun|profiles.active|docker run' README.md
```

This gives the run commands and the MySQL container settings. Check them against the files: this README mentions `docker-compose.yml`, which is not in the repo, and `./mvnw`, which fails because `.mvn/wrapper` is missing.

### The questions to answer

Language and version, build tool, entry point, port, external services, and required variables. Once you have all six, you can run the app and write its Dockerfile.

## 3. Project environment

The **environment** is everything the app needs around the code: tools, ports, services and settings.

### What the machine needs

• **Java:** 17 or newer. The run on 2026-12-23 used Java 25.0.5.1.
• **Build tool:** Maven. Gradle is also configured, but pinned to JDK 17.
• **Web server:** none to install. Tomcat 11.0.27 is inside the JAR.
• **Database:** none for H2. MySQL or PostgreSQL run as a separate service.
• **Ports:** 8080 for the app, 3306 for MySQL, 5432 for PostgreSQL.

### Profiles

A **profile** is a named group of settings. `SPRING_PROFILES_ACTIVE` picks one.

• **not set:** H2 in memory.
• **`mysql`:** reads `application-mysql.properties`.
• **`postgres`:** reads `application-postgres.properties`.

The repo has no separate dev, test or production profiles. These three only choose the database.

### Variables the app reads

With the `mysql` profile:

```
MYSQL_URL    default: jdbc:mysql://localhost/petclinic
MYSQL_USER   default: petclinic
MYSQL_PASS   default: petclinic
```

With the `postgres` profile:

```
POSTGRES_URL    default: jdbc:postgresql://localhost/petclinic
POSTGRES_USER   default: petclinic
POSTGRES_PASS   default: petclinic
```

### Variables the MySQL container reads

```
MYSQL_DATABASE        database created on first start
MYSQL_USER            same value as the app's MYSQL_USER
MYSQL_PASSWORD        same value as the app's MYSQL_PASS
MYSQL_ROOT_PASSWORD   admin password
```

### Optional Spring Boot overrides

These are not written in the code. Spring Boot lets an environment variable override any property.

```
SERVER_PORT                                 change port 8080
MANAGEMENT_ENDPOINTS_WEB_EXPOSURE_INCLUDE   limit Actuator, e.g. health,info
MANAGEMENT_SERVER_PORT                      move Actuator to another port
SPRING_SQL_INIT_MODE                        never = skip the SQL scripts
LOGGING_LEVEL_ORG_SPRINGFRAMEWORK           log detail, e.g. DEBUG
```

### How to set them

For one run, put them before the command:

```bash
SERVER_PORT=9090 java -jar target/spring-petclinic-4.0.0-SNAPSHOT.jar
```

To keep them in one place, create `app/.env`:

```bash
SPRING_PROFILES_ACTIVE=mysql
MYSQL_URL=jdbc:mysql://localhost:3306/petclinic
MYSQL_USER=petclinic
MYSQL_PASS=petclinic
```

Spring Boot does not load this file by itself, so load it into the shell first:

```bash
set -a; source .env; set +a
java -jar target/spring-petclinic-4.0.0-SNAPSHOT.jar
```

> [!warning]
> The repo has no `.gitignore`. Add `.env` to one before you commit, so passwords don't reach GitHub.

### Inside containers

`localhost` means the container itself. When the app and MySQL are both containers on one network, use the MySQL service or container name in `MYSQL_URL`, for example `jdbc:mysql://mysql:3306/petclinic`.

## 4. How to run it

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

• **`Access denied`:** the two passwords differ.
• **`Communications link failure`:** MySQL is not running or not ready.
• **Port 8080 in use:** add `SERVER_PORT=9090` before `java`.
• **Build error:** read the first `[ERROR]` line.

## 5. How to run the unit tests

A **unit test** checks one class on its own, without starting the application. An **integration test** starts the application and checks the parts together. Maven runs both with the same command, from `app/src/test/java`.

### What the repo has

84 test methods:

• **Unit (18):** one class, no Spring application, e.g. `PetValidatorTests`.
• **Web slice (42):** only the web layer, e.g. `OwnerControllerTests`.
• **Data slice (12):** only the database layer on H2, `ClinicServiceTests`.
• **Integration (12):** the whole application, e.g. `PetClinicIntegrationTests`.

A **slice test** starts only one part of Spring.

### Run them

Run these from the `app` folder. Use `mvn`, because `./mvnw` still fails (`.mvn/wrapper` is missing).

```bash
# all tests
mvn -B test

# unit tests only
mvn -B test -Dtest='ValidatorTests,VetTests,OwnerTests,PetValidatorTests,PetTypeFormatterTests,CrashControllerTests,I18nPropertiesSyncTest'

# one class
mvn -B test -Dtest=OwnerControllerTests

# one method (replace methodName)
mvn -B test -Dtest='OwnerControllerTests#methodName'
```

### Docker

`MySqlIntegrationTests` and `PostgresIntegrationTests` use **Testcontainers**, which starts a temporary database container for the test and removes it afterwards. You don't need to start a database yourself. Docker must be running, and your user must be able to use it without `sudo`. Without Docker these two classes are skipped.

### Read the result

```
Tests run: 84, Failures: 0, Errors: 0, Skipped: 0
```

• **Failure:** the test ran, and a result was not what it expected.
• **Error:** the test could not finish, for example the application did not start.
• **Skipped:** the test did not run, for example Docker is not available.

The details are in `target/surefire-reports/`:

```bash
grep -m5 "Caused by" target/surefire-reports/*.txt
```

### When tests run during a build

`mvn package` runs the tests before it builds the JAR, and stops if one fails. `-DskipTests` skips them. The build command in section 4 uses it, so run `mvn -B test` yourself, or run it in CI before building the image.

## 6. Before real deployment

• `docker/Dockerfile` is empty. Writing it is the next task.
• All Actuator endpoints are open. Limit them with `MANAGEMENT_ENDPOINTS_WEB_EXPOSURE_INCLUDE=health,info`.
• The sample passwords are for local practice only.

## References

• Repo: https://github.com/omartamer630/project1
• Spring Boot external configuration: https://docs.spring.io/spring-boot/reference/features/external-config.html
• Spring Boot Actuator: https://docs.spring.io/spring-boot/reference/actuator/endpoints.html
• Maven Surefire, running a single test: https://maven.apache.org/surefire/maven-surefire-plugin/examples/single-test.html
• Docker Engine on Fedora: https://docs.docker.com/engine/install/fedora/
• Fedora Java change: https://fedoraproject.org/wiki/Changes/Java25AndNoMoreSystemJdk
