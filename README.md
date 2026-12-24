# CodeAlpha Task 2 – Jenkins Remoting

## Project Overview
This project demonstrates Jenkins controller-agent communication
using Docker containers and Jenkins Remoting.

## Technologies Used
- Jenkins
- Docker
- Ubuntu (WSL)
- Java 21
- Linux

## Project Structure

- Dockerfile – Jenkins controller image
- agent-Dockerfile – Linux agent image
- Jenkinsfile – Jenkins pipeline configuration
- README.md – Project documentation

## Setup
1. Create a Docker network named `jenkins-net`.
2. Build the Jenkins controller image.
3. Build the Linux agent image.
4. Start the Jenkins controller and agent containers.
5. Configure an inbound agent in Jenkins.
6. Connect the agent using WebSocket.
7. Run the pipeline using the `linux-agent` label.

## Pipeline Verification

The Jenkins pipeline checks:

- Agent connection
- Linux username using `whoami`
- Java version
- Working directory using `pwd`

## Result

Successfully configured Jenkins controller-agent communication
and executed a pipeline on the Linux agent.
