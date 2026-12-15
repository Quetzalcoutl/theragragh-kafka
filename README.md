# TheraGraph Kafka Service

This folder contains a Docker Compose setup for running Kafka, Zookeeper, and Kafka UI on VM03 (the Rust VM).

## Setup on VM03 (IP: 168.228.7.38)

1. Clone this repo: `git clone https://github.com/Quetzalcoutl/theragragh-kafka.git`
2. Run `docker-compose up -d` to start all services.
3. Kafka will be available on:
   - Only inside the Docker network (Rust app and anything else on the shared network): `kafka:29092`
   - Nothing is published to the host. There is no external listener (pq-016).
4. Kafka UI: http://localhost:8081 (on VM03) or http://168.228.7.38:8081 (from other VMs)

## Configuration

- Replace `<VM03_IP>` in `docker-compose.yml` with VM03's IP for external access.
- Open no Kafka port on VM03's firewall.

## Usage

- Start: `docker-compose up -d`
- Stop: `docker-compose down`
- Logs: `docker-compose logs -f kafka`

## Environment Variables for Apps

- Rust app (on VM03, same Docker network): `KAFKA_BROKERS=kafka:29092`
- Indexer: Kafka is off in prod (`KAFKA_ENABLED` unset). If it ever turns on from another VM, add a TLS + client-certificate listener on the tailnet first; never a plaintext public one.