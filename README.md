# Java Full Stack

Three applications explore Java at different scales, from a console inventory tracker to a Spring Boot web application. Each project runs independently.

## Project guide

| Project | What to try | Engineering focus |
| --- | --- | --- |
| [Employee management](Module%20Project/Module%20-%203/employee-management-web) | Create an employee, edit the record and sort the directory. | Spring MVC, Thymeleaf, pagination and security |
| [CSV sales processor](Module%20Project/Module%20-%202/MultiThreadedFileProcessor) | Combine three sales files into one report. | Concurrent file processing and the builder pattern |
| [Inventory management](Module%20Project/Module%20-%201/Inventory%20Management%20System) | Add products, change stock levels and check the low-stock report. | Object modeling, file I/O and console interaction |

## Run the inventory tracker

From the repository root, use a JDK with both java and javac on your PATH. These commands were tested with JDK 21.

```sh
cd "Module Project/Module - 1/Inventory Management System"
javac -d out *.java
java -cp out Main
```

Choose **1** to manage products, **3** to update stock or **4** to see the low-stock report. Choose **5** to exit.

## Smaller examples

- [Spring Core](Spring%20Core) shows how dependency injection lets a message printer use either an email or an SMS service.
- [Maven projects](Maven%20Project) cover project structure and packaging a calculator as an executable JAR.
