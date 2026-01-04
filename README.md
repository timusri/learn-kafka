# Learn Kafka

A Docker-based Apache Kafka setup for learning and development purposes.

## Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    Docker Network                       │
│                                                         │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐ │
│  │  Zookeeper  │◄───│    Kafka    │◄───│    CMAK     │ │
│  │   :2181     │    │  :9092      │    │   :9000     │ │
│  └─────────────┘    └─────────────┘    └─────────────┘ │
│                            ▲                            │
└────────────────────────────┼────────────────────────────┘
                             │
                    Producer / Consumer
```

## Services

| Service   | Port | Description                          |
|-----------|------|--------------------------------------|
| Zookeeper | 2181 | Kafka cluster coordination           |
| Kafka     | 9092 | Message broker (host access)         |
| Kafka     | 29092| Message broker (internal Docker)     |
| CMAK      | 9000 | Web UI for Kafka management          |

## Quick Start

### 1. Start the Stack

```bash
docker compose up -d
```

### 2. Verify Services are Running

```bash
docker compose ps
```

### 3. Create a Topic

```bash
docker exec -it kafka kafka-topics --create \
  --topic test-topic \
  --bootstrap-server localhost:29092 \
  --partitions 1 \
  --replication-factor 1
```

### 4. List Topics

```bash
docker exec -it kafka kafka-topics --list --bootstrap-server localhost:29092
```

### 5. Produce Messages

```bash
docker exec -it kafka kafka-console-producer \
  --broker-list localhost:29092 \
  --topic test-topic
```

Type your messages and press Enter after each. Press `Ctrl+C` to exit.

### 6. Consume Messages

```bash
docker exec -it kafka kafka-console-consumer \
  --bootstrap-server localhost:29092 \
  --topic test-topic \
  --from-beginning
```

Press `Ctrl+C` to exit.

## CMAK (Kafka Manager) Setup

1. Open http://localhost:9000 in your browser
2. Click **Cluster** → **Add Cluster**
3. Fill in:
   - **Cluster Name**: `local-kafka`
   - **Cluster Zookeeper Hosts**: `zookeeper:2181`
4. Click **Save**

You can now browse topics, partitions, consumers, and more from the web UI.

## Useful Commands

### Topic Operations

```bash
# Describe a topic
docker exec -it kafka kafka-topics --describe \
  --topic test-topic \
  --bootstrap-server localhost:29092

# Delete a topic
docker exec -it kafka kafka-topics --delete \
  --topic test-topic \
  --bootstrap-server localhost:29092
```

### Consumer Groups

```bash
# List consumer groups
docker exec -it kafka kafka-consumer-groups --list \
  --bootstrap-server localhost:29092

# Describe a consumer group
docker exec -it kafka kafka-consumer-groups --describe \
  --group my-group \
  --bootstrap-server localhost:29092
```

### View Logs

```bash
# All services
docker compose logs -f

# Specific service
docker compose logs -f kafka
```

## Stop & Cleanup

```bash
# Stop services
docker compose down

# Stop and remove volumes (fresh start)
docker compose down -v
```

## Troubleshooting

### Kafka not starting?

Wait for Zookeeper to be healthy first:
```bash
docker compose logs zookeeper
```

### Connection refused on localhost:9092?

Ensure Kafka is fully started:
```bash
docker compose logs kafka | grep "started"
```

### CMAK not loading?

CMAK takes a moment to start. Check logs:
```bash
docker compose logs cmak
```

