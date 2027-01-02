FROM maven:3.9-eclipse-temurin-25 AS build

WORKDIR /app

COPY pom.xml .
RUN mvn dependency:go-offline

COPY src ./src

RUN mvn package -DskipTests

# ---- testing: JRE with a shell, easy to debug ----
FROM eclipse-temurin:25-jre-noble AS testing
WORKDIR /app
COPY --from=build /app/target/*.jar app.jar
USER 10001
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]

# ---- production: distroless, non-root (default target) ----
FROM gcr.io/distroless/java25-debian13:nonroot AS production
WORKDIR /app
COPY --from=build /app/target/*.jar app.jar
EXPOSE 8080
# the image entrypoint is already "java -jar"
CMD ["app.jar"]
