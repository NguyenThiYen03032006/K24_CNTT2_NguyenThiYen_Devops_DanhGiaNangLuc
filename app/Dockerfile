# Giai đoạn 1: Build JAR bằng Gradle + JDK 17
FROM gradle:8.10.2-jdk17-alpine AS build
WORKDIR /src
COPY build.gradle settings.gradle ./
COPY src ./src
RUN gradle bootJar --no-daemon

# Giai đoạn 2: Runtime chỉ có JRE 17 và tệp jar
FROM eclipse-temurin:17-jre-alpine
WORKDIR /app

RUN addgroup -S shop && adduser -S shop -G shop

ARG APP_VERSION=dev
ENV APP_VERSION=${APP_VERSION}

COPY --from=build /src/build/libs/shoplite.jar /app/shoplite.jar
RUN chown shop:shop /app/shoplite.jar

USER shop
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "/app/shoplite.jar"]
