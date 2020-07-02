# Welcome to the **Teamwork** project wiki!

## Project description

This is an API project which serves for Project Management and allows project leaders to create projects, add people and tasks on projects, log their working time for the specific task.

The project platform is based on multilayer architecture followed by the CQRS principle.

## Project architecture

* Domain layer - contains all entities for the domain of our application
* DataAccess layer - this layer is in charge of configuring database entities and relationships between them, and holds main Context class for applying configurations
* Application layer - which contains interfaces for every command and query in our system, which allows as to build the application independently of any implementation logic
* Implementation layer - holds implementation logic with every command and query in the system. Each of the commands and queries implements interfaces listed in the application layer
* API layer - executing commands and queries based on their implementations and returns appropriate status codes

## Project information

> The system uses a JWT Bearer type of authorization.

> Server-side validation for every command in the system using FluentValidation Package.

> Every Get query is searchable and returning paged response which allows you a lot of flexibility

> Granulation of privileges at the level of each user and each command/query

> Once the task is closed, email is sent to the project leader with key information

> Audit log - every single event in the system is tracked and recorded in the database with key information, which later can be searched by date from, date to and other

> DTO for transferring objects between server and client

> Automapping Entity and DTO classes with Automapper and AutoMapper.Extensions.Microsoft.DependencyInjection Packages

## Database Diagram

![Diagram](https://github.com/ruza1109/ASP-project/blob/master/AspDatabaseDiagram.PNG)













