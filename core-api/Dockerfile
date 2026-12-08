# Stage 1 : build
FROM eclipse-temurin:21-jdk-alpine AS builder
WORKDIR /app
COPY mvnw .
COPY .mvn .mvn
COPY pom.xml .
COPY src ./src
RUN ./mvnw package -DskipTests -q
# Stage 2 : runtime
FROM eclipse-temurin:21-jre-alpine AS runtime
WORKDIR /app
# Apply the OS security updates published since the base image was built (OpenSSL, BusyBox...),
# then run as a numeric non-root user, so Kubernetes can enforce runAsNonRoot.
RUN apk upgrade --no-cache \
 && addgroup -S -g 10001 app && adduser -S -u 10001 -G app app
COPY --from=builder --chown=10001:10001 /app/target/*.jar app.jar
USER 10001
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
