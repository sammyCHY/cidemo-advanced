# Continuous Integration Demo

A Spring Boot sample application used to demonstrate a CI workflow across source control, Maven, Jenkins, Docker, and Docker Hub.

## Workflow scope

The documented workflow checks out the repository, builds the application package, builds a container image, and pushes the image to a Docker Hub repository. The repository includes a `Jenkinsfile`, a `Dockerfile`, and a Maven project.

## Prerequisites

- Java and Maven compatible with the project configuration.
- Git, Docker, and a Jenkins instance with the required plugins.
- A Docker Hub repository and Jenkins credentials configured outside the source tree.

## Build locally

```bash
./mvnw clean package
```

Run the packaged application with:

```bash
java -jar target/cidemo-0.0.1-SNAPSHOT.jar
```

To build the image, inspect the `Dockerfile` and use a local tag:

```bash
docker build -t cidemo:local .
```

## Security

Configure registry credentials in Jenkins Credentials and reference them from the pipeline. Do not place tokens in the Jenkinsfile or commit them to Git.

## Project context

This is a CI learning/demo project. The pipeline demonstrates automation concepts; it is not evidence of a production deployment.
