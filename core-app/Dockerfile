FROM gradle:8.7-jdk17-alpine AS builder

WORKDIR /app

COPY build.gradle.kts settings.gradle ./
COPY core-app/build.gradle.kts ./core-app/
COPY core-app/src ./core-app/src

RUN gradle build

FROM eclipse-temurin:17-jre-alpine

WORKDIR /app

COPY --from=builder /app/core-app/build/libs/core-app.jar app.jar

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "app.jar"]