# Production image for the Spring Boot server (Java 25, Maven wrapper).
FROM eclipse-temurin:25-jdk AS build
WORKDIR /src
COPY .mvn .mvn
COPY mvnw pom.xml ./
COPY checkstyle.xml eclipse-formatter.xml ./
COPY src src
# `sh ./mvnw` works even if the executable bit is lost. Tests and lint run in CI, not here.
RUN sh ./mvnw -B -q package -DskipTests

FROM eclipse-temurin:25-jre
WORKDIR /app
COPY --from=build /src/target/server-0.0.1-SNAPSHOT.jar app.jar
EXPOSE 8080
# Exec form, so `command: ["--seed"]` in compose is passed to the app as an argument.
ENTRYPOINT ["java", "-jar", "/app/app.jar"]
