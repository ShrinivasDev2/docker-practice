#Stage:1

FROM maven:3.9-eclipse-temurin-17 AS builder

WORKDIR /app

COPY pom.xml .

COPY src ./src

RUN mvn clean package -DskipTests

#Stage:2

FROM tomcat:10.1-jdk17

RUN rm  -rf /usr/local/tomcat/webapps/*

RUN sed -i 's/port="8080"/port="8090"/' /usr/local/tomcat/conf/server.xml

#Stage:3

COPY --from=builder /app/target/*.war /usr/local/tomcat/webapps/ROOT.war

#Stage:3

EXPOSE 8090

#Stage:4

ENTRYPOINT ["catalina.sh", "run"]
