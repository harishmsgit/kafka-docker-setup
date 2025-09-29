# kafka-docker-setup

This repository provides a simple and efficient setup for running Apache Kafka 4.0 in KRaft mode (without Zookeeper) using Docker. It is designed for developers and teams who want to quickly spin up a Kafka environment for development, testing, or learning purposes.

---

## KRaft Setup Without Zookeeper

This repository demonstrates how to set up Apache Kafka 4.0 using KRaft mode (no Zookeeper dependency).

> **Note:** Kafka 4.0 starts KRaft mode with no support for Zookeeper.

### How to Set Up from the Beginning

1. **Install Docker Desktop and run it**  
   (Skip this step if you already have Docker installed and running.)

2. **Open IntelliJ IDEA**  
   - Create a file named `docker-compose.yaml` in your project, or in any local directory.

3. **Open Terminal in the IntelliJ project path**  
   (Or navigate to your chosen directory in any terminal.)

4. **Start Kafka in KRaft mode**  
   ```bash
   docker compose up -d
   ```

5. **Check Docker status**  
   ```bash
   docker images
   docker ps
   docker ps -a
   ```

6. **Stop Kafka and remove volumes**  
   ```bash
   docker compose down -v
   docker-compose up -d
   ```

7. **Manually stop and remove Kafka containers (optional)**  
   ```bash
   docker stop <CONTAINER_ID>
   docker rm <CONTAINER_ID>
   ```

---

## Features

- Docker Compose setup for Kafka 4.0 (KRaft mode)
- No Zookeeper dependency
- Easy configuration and scalability
- Ideal for local development and testing

## Prerequisites

- [Docker](https://docs.docker.com/get-docker/)
- [Docker Compose](https://docs.docker.com/compose/)

## Usage

- Connect your producer/consumer applications to `localhost:9092`.
- Use Kafka command-line tools or client libraries to interact with your cluster.

## Language Composition

This repository primarily contains configuration files (YAML, Docker-related files) and scripts to automate Kafka setup.  
Refer to the GitHub "Languages" section for a detailed language composition breakdown.

## Contributing

Pull requests are welcome! For major changes, please open an issue first to discuss what you would like to change.

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

## Author

- **GitHub**: [harishmsgit](https://github.com/harishmsgit)

---

