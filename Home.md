Documenting what I have learned/practiced (Resource:udemy - Microservices with Spring Boot and Spring Cloud).

I will be building a Spring Boot Restful WebService app which will create and get the details of user and posts.

System set-up:
1. Java 8
2. IntelliJ IDEA 2020.3.3 (Ultimate Edition) 

**Microservices with Spring Boot:**
Following are the steps I have followed for building this spring boot application.
1. Used Spring Initializr to generate the Maven project of Spring Boot version 2.4.4.
2. Created a new repository in GitHub and added project in my local to the repo.
3. Imported project into IntelliJ.
4. Once the project is imported I checked the pom.xml to make sure I have all the dependencies needed for this application.

Points to be noted:
* While creating to another resource within a resource, Resource and ControllerLinkBuilder has been used. I didn't find these classes in the spring boot version I am using.
* Issue with swagger dependency:even though dependency is included in pom.xml and configured by creating a class, spring boot is not able to pick up this from the class path. Have to look into this.
* I have used @JsonIgnoreProperties to resolve Fortify Static Scan issues but I learned that this can be used to do static filtering of the response.   
     > @JsonIgnoreProperties at class level.
     > @JsonIgnore at field level.

**Microservices with Spring Boot and Spring Cloud:**
1. I followed the same steps (Microservices with Spring Boot) for building this application. I have an issue with Lombok.jar, for some reason this jar is not getting recognized from the class path. So, for this project I added this dependency while creating project using spring initializr.
2. After importing project into workspace, I tried starting the application but didn't start as spring.config.import property hasn't been defined. So, I added spring.cloud.config.import-check.enabled=false property to the application.properties and later in case if I want to import it I can enable by setting the property value to 'true'.




