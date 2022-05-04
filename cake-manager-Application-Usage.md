Welcome to the cake-manager wiki!

cake manager spring boot application 
Run the following to build the jar from the root of the application; 
mvn clean install -U

Run the following from the root of the project to Start application with mvn;
mvn spring-boot:run

postman collection is available in the following file attached with the git project; 
CodeChallenge.postman_collection.json

stop application with postman request; 
http://localhost:8081/cake-manager/shutdownContext

Application Setup on IntelliJ;
![image](https://user-images.githubusercontent.com/13404583/166642841-069a7270-8062-4797-86d1-2cda5778e572.png)

For the maven build, due some missing configuration (did not have much time to investigate), the tests are not running as part of the maven build. However I can run them individually on the IDE. here are the test evidences;
![image](https://user-images.githubusercontent.com/13404583/166642321-307f4493-a957-41cb-924d-0f72c60e8ba1.png)

![image](https://user-images.githubusercontent.com/13404583/166642379-c97315ba-3070-4627-8d56-ab887e31b827.png)

![image](https://user-images.githubusercontent.com/13404583/166642465-7d6742f8-8cad-4dde-a8e2-0971f7b52f06.png)

