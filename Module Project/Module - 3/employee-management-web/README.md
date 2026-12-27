# Employee management web app

A Spring Boot application for managing employees and departments through server-rendered Thymeleaf pages. The employee directory supports creating, editing and deleting records, sorting columns and paging through results.

## Run locally

Use JDK 22 and Maven. From this directory, run the following command.

```sh
mvn spring-boot:run
```

Open [the login page](http://localhost:8080/login). Employee data lives in memory, so changes disappear when the application restarts.

## Follow a request

1. [EmployeeController](src/main/java/com/example/controller/EmployeeController.java) maps directory and form requests to service methods.
2. [EmployeeService](src/main/java/com/example/service/EmployeeService.java) manages the records and selects the requested page in sort order.
3. [The directory template](src/main/resources/templates/employees.html) renders the results and links to the edit form.

[Return to the Java project guide](../../../README.md)
