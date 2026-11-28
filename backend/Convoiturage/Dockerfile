# Image de l'API YOBALEMAsn (Spring Boot 4, Java 21), utilisée par Render (render.yaml à la racine du dépôt).
# Construction locale : docker build -t yobalemasn-api backend/Convoiturage

# 1. Compilation (les tests tournent avant le push, pas pendant le déploiement)
FROM maven:3.9-eclipse-temurin-21 AS build
WORKDIR /src
COPY pom.xml .
RUN mvn -B -q dependency:go-offline || true
COPY src src
RUN mvn -B -q -DskipTests package

# 2. Exécution : JRE seul, utilisateur non root
FROM eclipse-temurin:21-jre
WORKDIR /app
RUN useradd --system --create-home appli && mkdir -p /app/uploads && chown appli /app/uploads
COPY --from=build /src/target/*.jar app.jar
USER appli

ENV SPRING_PROFILES_ACTIVE=prod \
    STOCKAGE_REPERTOIRE=/app/uploads \
    JAVA_TOOL_OPTIONS="-XX:MaxRAMPercentage=75 -XX:+UseSerialGC"
EXPOSE 8080

# Render fournit le port dans $PORT ; 8080 par défaut ailleurs.
ENTRYPOINT ["sh", "-c", "exec java -Dserver.port=${PORT:-8080} -jar app.jar"]
