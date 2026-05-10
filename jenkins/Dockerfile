FROM ubuntu:24.04

RUN apt-get update && apt-get install -y \
    fontconfig \
    openjdk-21-jdk \
    wget \
    && rm -rf /var/lib/apt/lists/*

ENV JENKINS_HOME /var/jenkins_home
ENV JENKINS_PORT 8080
RUN wget -O /usr/share/jenkins.war https://get.jenkins.io/war-stable/latest/jenkins.war

VOLUME /var/jenkins_home

EXPOSE 8080 50000

CMD java -Djenkins.install.runSetupWizard=false -jar /usr/share/jenkins.war --httpPort=8080
