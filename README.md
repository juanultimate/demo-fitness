# Fitness API

[![Build Status](https.travis-ci.org/juanultimate/demo-fitness.svg?branch=master)](https.travis-ci.org/juanultimate/demo-fitness)

## About

This project is a Spring Boot RESTful API for a fitness application. It is intended to manage test features.

## Building the project

To build the project, you can use the Gradle wrapper:

```bash
./gradlew build
```

## Running tests

The project has different test sets. You can run them using the following commands:

* **Unit tests:** `./gradlew testUnitarios`
* **Integration tests:** `./gradlew testIntegracion`
* **End-to-end tests:** `./gradlew testEndToEnd`
* **Architecture tests:** `./gradlew testArquitectura`

To run all tests, you can use the following command:

```bash
./gradlew test
```

## API Documentation

The API documentation can be found in the `api-specs/peps.yml` file. This file follows the OpenAPI 3.0.0 specification.
