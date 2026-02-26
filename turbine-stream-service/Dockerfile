#FROM java:8-jre
# 替换过时的 java:8-jre 为 openjdk:8-jre
FROM eclipse-temurin:8-jre
MAINTAINER Chi Dov <d.chiproeng@gmail.com>

ADD ./target/turbine-stream-service.jar /app/
CMD ["java", "-Xmx200m", "-jar", "/app/turbine-stream-service.jar"]

EXPOSE 8989