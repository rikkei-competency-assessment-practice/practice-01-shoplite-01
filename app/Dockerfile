FROM gradle:8.10.2-jdk17-alpine AS build
WORKDIR /src

COPY build.gradle settings.gradle ./
COPY src ./src

RUN gradle bootJar --no-daemon

FROM eclipse-temurin:17-jre-alpine
WORKDIR /app

RUN addgroup -S app && adduser -S app -G app

COPY --from=build /src/build/libs/shoplite.jar app.jar

ARG APP_VERSION=dev
ENV APP_VERSION=${APP_VERSION}

USER app

EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
