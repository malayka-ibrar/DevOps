# Lab 12 — Jenkins Freestyle CI, Maven Builds and Docker Image Publishing

## Student Information

- Name: Malayka Ibrar
- University: Fatima Jinnah Women University
- Program: BSCS
- Semester: 4th
- Section: B
- GitHub Username: malayka-ibrar

## Lab Objectives

1. Install and configure Jenkins using Docker.
2. Configure Maven and Node.js tools in Jenkins.
3. Create Jenkins Freestyle jobs and configure downstream builds.
4. Pull a Java Maven project from GitHub.
5. Execute Maven test and package builds.
6. Build and tag a Docker image and configure Jenkins Docker access.
7. Nexus publishing was not completed.

## Environment

- Operating System: Ubuntu
- Jenkins: Docker container
- Maven: 3.9.x
- Node.js: 26.x
- Docker: 29.1.3

## Docker Image

- Local image: java-maven-app:latest
- Docker Hub tag: malaykaibrar/java-maven-app:latest

## Repository Structure

- screenshots/: Lab screenshots
- assets/: Supporting assets
- README.md: Lab documentation
- Lab12_Solution.pdf: Final lab report (to be added)

## Completion Notes

Jenkins was configured with persistent storage and Docker socket access.
Freestyle jobs were created for Maven, npm and Node.js verification.
The Java Maven repository was checked out and built.
The Docker image was built and tagged.

Docker Hub remote publishing and Nexus publishing still require final verification.
Nexus configuration was skipped.

## Screenshots

Screenshots will be added to the screenshots directory.
