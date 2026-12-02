FROM gradle:8.10.2-jdk17-alpine AS build
WORKDIR /src
ENV GRADLE_OPTS="-Djava.net.preferIPv4Stack=true"

COPY build.gradle settings.gradle ./
COPY gradle ./gradle
COPY src ./src
ENV GRADLE_OPTS="-Djava.net.preferIPv4Stack=true"
RUN --mount=type=cache,target=/root/.gradle \
    gradle bootJar --no-daemon --console=plain -Dorg.gradle.jvmargs="-Djava.net.preferIPv4Stack=true -Xmx512m" -DsystemProp.java.net.preferIPv4Stack=true

FROM eclipse-temurin:17-jre-alpine
WORKDIR /app

RUN addgroup -S app && adduser -S app -G app

COPY --from=build --chown=app:app /src/build/libs/shoplite.jar /app/shoplite.jar

USER app

ARG APP_VERSION=dev
ENV APP_VERSION=${APP_VERSION}

EXPOSE 8080

HEALTHCHECK --interval=10s --timeout=3s --start-period=20s --retries=5 \
  CMD wget -qO- "http://localhost:${SERVER_PORT:-8080}/actuator/health" | grep -q '"status":"UP"' || exit 1

ENTRYPOINT ["java", "-jar", "/app/shoplite.jar"]
