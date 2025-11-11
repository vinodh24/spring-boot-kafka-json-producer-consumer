# Spring Boot Kafka Producer and Consumer Example

Purpose
This project demonstrates a Spring Boot application that produces and consumes JSON messages with Apache Kafka. This README provides a minimal, repeatable checklist to build, run, test and verify the whole project locally and in CI.

Prerequisites
- JDK 17+ (matching project's pom)
- Maven 3.6+ (or Gradle if the project uses it)
- Docker & Docker Compose (for local Kafka)
- git (optional)

Quickstart (one-liner)
1. Start local Kafka with Docker Compose.
2. Build: mvn clean package
3. Run: mvn spring-boot:run
4. Verify: POST to producer endpoint and observe consumer logs or use kafka-console-consumer.

Local Kafka (docker-compose)
Save the snippet below as `docker-compose.kafka.yml` and run `docker-compose -f docker-compose.kafka.yml up -d`.

```yaml
version: '2'
services:
  zookeeper:
    image: confluentinc/cp-zookeeper:7.4.0
    environment:
      ZOOKEEPER_CLIENT_PORT: 2181
    ports:
      - "2181:2181"

  kafka:
    image: confluentinc/cp-kafka:7.4.0
    depends_on: [zookeeper]
    environment:
      KAFKA_BROKER_ID: 1
      KAFKA_ZOOKEEPER_CONNECT: "zookeeper:2181"
      KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://localhost:9092
      KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR: 1
    ports:
      - "9092:9092"
```

Start / Stop
- Start: docker-compose -f docker-compose.kafka.yml up -d
- Stop: docker-compose -f docker-compose.kafka.yml down

Build & Run
- Build: mvn -B clean package
- Run (Maven): mvn spring-boot:run
- Run (jar): java -jar target/<artifact>.jar

Configuration
Check src/main/resources/application.yml or application.properties for:
- spring.kafka.bootstrap-servers (set to localhost:9092 for local)
- topic names used by producer/consumer
Override properties via environment variables or -Dspring.profiles.active=local if needed.

End-to-end verification
1. Start Kafka and the application.
2. Produce a message (adjust endpoint/path to your controller):
   curl -X POST -H "Content-Type: application/json" \
     -d '{"id":"1","name":"test"}' \
     http://localhost:8080/api/produce
3. Consume messages with console consumer (inside kafka container or locally):
   docker exec -it <kafka_container_name> \
     kafka-console-consumer --bootstrap-server localhost:9092 --topic <topic> --from-beginning
4. Or verify consumer logs in the app output.

Tests
- Unit tests: mvn test
- Integration tests: use Testcontainers for Kafka or run with local Kafka and a profile: mvn -Dspring.profiles.active=local test

Diagnostics & Troubleshooting
- Connection refused: verify bootstrap server (localhost:9092) and Docker port mappings.
- Serialization errors: confirm producer serializer and consumer deserializer (JSON classes and object mapper).
- Topic not found: ensure topic is created or allow auto-create in Kafka (not recommended for prod).

CI recommendations
- Use Testcontainers for Kafka in integration tests to avoid Docker Compose in CI.
- Run: build, tests, static analysis, dependency checks.
- Useful checks: mvn -B -DskipTests=false clean package, mvn org.owasp:dependency-check-maven:check

Useful commands summary
- Start Kafka: docker-compose -f docker-compose.kafka.yml up -d
- Build: mvn clean package
- Run: mvn spring-boot:run
- Tests: mvn test
- Dependency tree: mvn dependency:tree

Contributing
- Open PRs, ensure tests and linters pass, document new config or topics here.

Minimal checklist before PR
- [ ] Project builds successfully
- [ ] Unit tests pass
- [ ] Application connects to Kafka
- [ ] Producer publishes messages
- [ ] Consumer receives messages
