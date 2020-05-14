
This wiki provides an overview of the process of converting a Spring Application to a Quarkus Application.

## PREREQUISITES
Java 11 or higher
Maven 3.6.3 or higher

## STEP 1: Generate Quarkus Dependencies
In order to convert the Spring Application to a Quarkus application, we will need the necessary Quarkus dependencies: 

```
mvn io.quarkus:quarkus-maven-plugin:1.4.2.Final:create \
    -DprojectGroupId=org.acme \
    -DprojectArtifactId=survey-quarkus-spring-service \
    -DclassName="com.redhat.appdevpractice.samples.survey.controller" \
    -Dextensions="spring-web,spring-di,spring-data-jpa,resteasy-jsonb,jdbc-postgres,hibernate-orm,rest-assured,hibernate-orm,quarkus-agroal" \     
    -Dpath="/hello"
```

## STEP 2: Clone repo of Spring Application 

Create a local copy of the AppDev Spring Rest Survey Group repository

```
git clone https://github.com/redhat-appdev-practice/spring-rest-surveygroups.git
```

## STEP 3: Replace the contents of the Spring Application pom.xml with the contents of the Quarkus Application pom.xml. 


## STEP 4: Update the  SurveyController

Prerequisites: Add the following imports to SurveyController.java

```java
import javax.enterprise.context.ApplicationScoped;
import javax.transaction.Transactional;
import javax.ws.rs.core.Context;
import javax.ws.rs.core.UriInfo;
```

### 4.1: Add annotations to SurveyController class
Add the @ApplicationScoped and @RegisteredClient annotations to the top of the SurveyController class: 

```java
@CrossOrigin
@RestController
@ApplicationScoped
@RegisterRestClient
public class SurveyController { ... }
```

### 4.2: Add UriInfo Context
Quarkus does not support the ServletUriComponentsBuilder. Instead we will use the Javax UriInfo and Context. Declare the following: 

```java
@Context
private UriInfo info;
```

### 4.3: Edit the POST createSurvey
First, add the @Transactional annotation to the POST method. Quarkus contains a Transactional manager that 
that coordinates and exposes transactions to your applications. Each extension dealing with persistence will 
integrate with it for you. To learn more: https://quarkus.io/guides/transaction

```java
@PostMapping("/surveygroups")
@Transactional
public ResponseEntity<String> createSurvey(@RequestBody NewSurveyGroupResource newSurveyGroup) { .. }
```

Secondly, replace the URI ```URI location = ``` line to the following: 

```java
URI location = info.getAbsolutePathBuilder().path("/{surveyGroupId}").build(surveyGroup.getGuid());
```

### 4.4: Edit the GET getSurveyGroups 
Add the @Transactional annotation.

```java
@GetMapping("/surveygroups/{surveyGroupId}")
@Transactional
public ResponseEntity<SurveyGroupResource> getSurveyGroup(@PathVariable("surveyGroupId") String surveyGroupId) { ... }
```

### 4.5: Edit the GET getSurveyGroup
Add the @Transactional annotation.

```java
@GetMapping("/surveygroups/{surveyGroupId}")
@Transactional
public ResponseEntity<SurveyGroupResource> getSurveyGroups() { ... }
```

### 4.6: Edit the PUT saveSurveyGroup
Add the @Transactional annotation.

```java
@PutMapping("/surveygroups/{surveyGroupId}")
@Transactional
public ResponseEntity<SurveyGroupResource> saveSurveyGroup(@PathVariable String surveyGroupId,
	@RequestBody SurveyGroupResource surveyGroupResource) { ... }



