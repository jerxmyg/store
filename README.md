# Store — Spring Boot REST API

A lightweight Spring Boot web application demonstrating core MVC concepts including request mapping, controller structure, and static resource serving.

## Tech Stack

- Java 26
- Spring Boot 4.1.0
- Spring MVC (spring-boot-starter-web)
- Spring Boot DevTools
- Maven

## Overview

Built as a quick hands-on refresher on Spring Boot 4.x, exploring the changes from 3.x — particularly the Jakarta namespace migration and updated dependency management.

## Running Locally

```bash
./mvnw spring-boot:run -DskipTests
```

Then open your browser at `http://localhost:8080`.

## Running Tests

```bash
./mvnw test
```

## Project Structure

```
src/
├── main/
│   ├── java/com/jerxmygspringboottut/store/
│   │   ├── StoreApplication.java      # Entry point
│   │   └── HomeController.java        # Handles requests to /
│   └── resources/
│       └── static/
│           └── index.html             # Served at /
└── test/
    └── java/com/jerxmygspringboottut/store/
        └── StoreApplicationTests.java # Spring context load test
```
