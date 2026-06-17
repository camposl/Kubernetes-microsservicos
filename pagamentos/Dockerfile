FROM maven:3.9.16-eclipse-temurin-17-noble AS build
WORKDIR /app
COPY pom.xml .
COPY src /app/src
RUN mvn clean package -DskipTests

FROM eclipse-temurin:17.0.19_10-jre-noble
WORKDIR /app
COPY --from=build /app/target/pagamentos-0.0.1-SNAPSHOT.jar .
CMD [ "java", "-jar", "pagamentos-0.0.1-SNAPSHOT.jar" ]
