FROM eclipse-temurin:25-jdk AS base
WORKDIR /app
COPY .mvn .mvn
COPY mvnw pom.xml ./
RUN ./mvnw -B dependency:go-offline

FROM base AS dev
COPY . .
CMD ["./mvnw", "-B", "spring-boot:run"]

FROM base AS build-env
COPY src src
RUN ./mvnw -B package -DskipTests

FROM eclipse-temurin:25-jre
WORKDIR /app
COPY --from=build-env /app/target/*.jar app.jar
USER 1000
EXPOSE 8080
CMD ["java", "-jar", "app.jar"]
