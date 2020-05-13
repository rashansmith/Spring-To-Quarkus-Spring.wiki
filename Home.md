# Welcome to the Spring-To-Quarkus-Spring wiki!

This wiki provides an overview of the process of converting a Spring Application to a Quarkus Application.

### STEP 1: Generate Quarkus Dependencies
In order to convert the Spring Application to a Quarkus application, we will need the necessary Quarkus dependencies: 

`mvn io.quarkus:quarkus-maven-plugin:1.4.2.Final:create \`
    `-DprojectGroupId=org.acme \`
    `-DprojectArtifactId=survey-quarkus-spring-service \`
    `-DclassName="com.redhat.appdevpractice.samples.survey.controller" \`
    `-Dextensions="spring-web,spring-di,spring-data-jpa,resteasy-jsonb, \`
      jdbc-postgres,hibernate-orm,quarkus-agroal, \`
    `-Dpath="/hello"`



