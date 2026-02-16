FROM eclipse-temurin:17-jdk
WORKDIR /app
COPY target/demo-0.0.1-SNAPSHOT.jar auth-service.jar
ENTRYPOINT ["java", "-jar", "auth-service.jar"]
