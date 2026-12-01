FROM eclipse-temurin:21-jre

WORKDIR /app

COPY target/ERPMonolith-*.jar app.jar

EXPOSE 8080

LABEL authors="dara"

ENTRYPOINT ["java", "-jar", "app.jar"]