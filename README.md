<div align="center">
  <h1>Hello</h1>
  <p><strong>👋 Build, run and containerise a small Spring Boot service for a CI/CD exercise.</strong></p>
  <p>
    <a href="#run-locally">🚀 Run locally</a> ·
    <a href="#build-a-container">🐳 Container</a> ·
    <a href="#read-the-walkthrough">📖 Walkthrough</a> ·
    <a href="https://github.com/Sunagatov/Hello/issues">🐛 Issues</a>
  </p>
  <p>
    <a href="pom.xml"><img alt="Spring Boot" src="https://img.shields.io/badge/Spring_Boot-357A38?style=flat-square"></a>
    <a href="Dockerfile"><img alt="Docker" src="https://img.shields.io/badge/Docker-245CA6?style=flat-square"></a>
  </p>
  <p>
    <a href="https://github.com/Sunagatov/Hello/releases/latest"><img src="https://img.shields.io/github/v/release/Sunagatov/Hello?style=flat-square&amp;logo=github&amp;label=Release" alt="Latest release"></a>
    <a href="https://github.com/users/Sunagatov/packages/container/package/hello"><img src="https://img.shields.io/badge/GHCR-Linux%20AMD64-2563A5?style=flat-square&amp;logo=docker&amp;logoColor=white" alt="Linux AMD64 container packages"></a>
  </p>
  <p>
    <a href="https://buymeacoffee.com/lucky_1uck">
      <img src="https://img.shields.io/badge/Support_the_project-FFDD00?style=for-the-badge&amp;logo=buymeacoffee&amp;logoColor=black" alt="Support the project" width="260" height="40">
    </a>
  </p>
</div>

<a name="release-files"></a>

## 📦 Release downloads

[Release notes and files](https://github.com/Sunagatov/Hello/releases/latest) · [Image digests](https://github.com/Sunagatov/Hello/releases/download/v2026.12.15/images.lock.json) · [SHA256SUMS](https://github.com/Sunagatov/Hello/releases/download/v2026.12.15/SHA256SUMS)

[Linux AMD64 image](https://github.com/users/Sunagatov/packages/container/package/hello) · [Executable JAR](https://github.com/Sunagatov/Hello/releases/download/v2026.12.15/hello-2026.12.15.jar)

```sh
docker pull ghcr.io/sunagatov/hello:2026.12.15
```

Run `docker run --rm -p 127.0.0.1:8080:8080 ghcr.io/sunagatov/hello:2026.12.15` and check `http://localhost:8080/` for `Hello World!`.

## ✅ Check the same endpoint twice

Run the service locally first, then stop it before binding the container to the same port. In each case, request `http://localhost:8080/` and check for **Hello World!**.

If the local request succeeds but the container request fails, check which JAR the [image build](Dockerfile) copies and which port Docker publishes. The [controller](src/main/java/com/zufarexplainedit/hello/HelloController.java) defines the response for both runs.

## What it does

`GET /` returns:

```text
Hello World!
```

The project includes Spring Boot Actuator, the Micrometer Prometheus registry
and a Dockerfile so the service can be used in deployment and monitoring exercises.

## Run locally

Install JDK 11 and Maven:

```bash
mvn package
mvn spring-boot:run
```

Open `http://localhost:8080/`, or check the endpoint from a terminal:

```bash
curl http://localhost:8080/
```

## Build a container

After the Maven build:

```bash
docker build -t hello .
docker run --rm -p 8080:8080 hello
```

## Read the walkthrough

The accompanying article explains the larger pipeline with AWS, Kubernetes,
Docker, Ansible, Git, Maven and Jenkins:

[Building a CI/CD Pipeline](https://hackernoon.com/building-a-cicd-pipeline-with-aws-k8s-docker-ansible-git-github-apache-maven-and-jenkins).

For supporting setup guides, see [DevOps](https://github.com/Sunagatov/DevOps).
This repository contains the sample application; the full pipeline is described
in those resources.
