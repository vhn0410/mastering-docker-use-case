# FROM openjdk:8-jdk
# FROM eclipse-temurin:8-jdk-alpine
FROM eclipse-temurin:8-jre-alpine

EXPOSE 8082

ADD target/service-one.jar app.jar

RUN /bin/sh -c 'touch /app.jar'

ENTRYPOINT ["java", "-Xmx256m", "-Xss32m", "-Djava.security.egd=file:/dev/./urandom", "-jar", "/app.jar"]