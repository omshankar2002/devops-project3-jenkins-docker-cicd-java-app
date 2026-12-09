FROM tomcat:11.0

RUN rm -rf /usr/local/tomcat/webapps/*

COPY webapp/target/*.war /usr/local/tomcat/webapps/ROOT.war
