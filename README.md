# TodoApp-Mono_MVC_app-FORM

A Kotlin and Spring Boot web application project organized around an MVC-style server-rendered application. The Gradle build includes Thymeleaf views, Spring Data JPA persistence and Spring Security.

## Technology stack

- Kotlin
- Spring Boot
- Spring MVC
- Thymeleaf and Thymeleaf Spring Security integration
- Spring Security
- Spring Data JPA
- MariaDB JDBC driver
- Gradle

## Prerequisites

- JDK 25
- Git
- A MariaDB server

## Getting started

Clone the repository:

```bash
git clone https://github.com/Nathanan07/TodoApp-Mono_MVC_app-FORM.git
cd TodoApp-Mono_MVC_app-FORM
```

Run the application:

```bash
./gradlew bootRun
```

On Windows:

```powershell
.\gradlew.bat bootRun
```

Build and test:

```bash
./gradlew build
./gradlew test
```

## Configuration

Set the database connection properties in `src/main/resources/application.properties` for your local MariaDB environment. Review the Spring Security configuration in the source before exposing the application. Never commit production credentials or secret keys.

## Project structure

- `src/main/kotlin` — application code, including MVC and persistence components
- `src/main/resources/templates` — Thymeleaf templates
- `src/main/resources/static` — static assets
- `src/main/resources/application.properties` — application configuration
- `documentation/` — project documentation
- `build.gradle.kts` — build configuration

## Status

This is a development/learning project. The exact workflows and available forms are defined by the current source code.

## Author

[Nathanan07](https://github.com/Nathanan07)
