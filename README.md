# 🏗️ Architecture & Key Concepts

This project implements a distributed event-driven architecture designed to be highly available, resilient to failures, and to guarantee strict data consistency (zero message loss).

### 1. Hexagonal Architecture (Ports & Adapters)

The code is structured according to Clean Architecture principles:

* **Domain Isolation:** Business logic (e.g., order validation) is completely independent of frameworks, the database, or the messaging system.
* **Decoupling:** Communication with Kafka and the database is handled through interfaces (Ports) implemented by Adapters in the Infrastructure layer.

### 2. Transactional Outbox Pattern

To solve the critical "Dual-Write" problem (writing to the database AND publishing to Kafka simultaneously):

* **Atomicity Guarantee:** The business event and the entity are saved in the database within one single local transaction.
* **Asynchronous Poller:** A background process reads pending events (`processed = false`) and sends them to Kafka asynchronously.
* **Native Idempotency:** Each event has a unique technical UUID used as the Kafka key, allowing consumers to easily filter network duplicates.

### 3. Kafka KRaft Cluster (High Availability)

The messaging infrastructure relies on a local 3-broker Kafka cluster (without ZooKeeper), configured for fault tolerance (Chaos Engineering):

* **Maximum Delivery Safety (`acks=all`):** The producer requires confirmation from the Leader broker AND at least one replica before acknowledging the send.
* **Resilience (`min.insync.replicas=2`):** The system can survive the loss of one server without interruption. If two servers go down, Kafka blocks writes to protect the data, and the system recovers automatically once they restart (the Outbox resumes processing).
* **Dead Letter Queue (DLQ):** Consumers implement a *Retry* mechanism (e.g., 3 attempts with a one-second delay between attempts). In case of a permanent failure, the failed message is isolated in a dedicated `.DLQ` topic without blocking the rest of the flow.

## Objective

Verify that the Kafka cluster continues to operate when a broker fails, using **replication**, **ISR**, and `min.insync.replicas`.

## 1. Check the cluster

```bash
/opt/kafka/bin/kafka-topics.sh \
  --bootstrap-server kafka-1:29092 \
  --describe \
  --topic order-events-secure
```

Verify that the topic has **3 partitions** and a **ReplicationFactor of 3**.

Each partition therefore has a replica on each of the 3 brokers.

```text
Partition 0 → Replicas: 2,3,1
Partition 1 → Replicas: 3,1,2
Partition 2 → Replicas: 1,2,3
```

## 2. Stop one broker

```bash
docker stop kafka-1
```

2 brokers remain available.

New events are then created to verify that Kafka continues to accept writes.

With:

```text
replicas = 3
min.insync.replicas = 2
acks = all
```

the 2 remaining replicas are still sufficient to validate the write.

## 3. Restart the broker

```bash
docker start kafka-1
```

The broker rejoins the cluster and its replicas resynchronize.

## 4. Stop a second broker

```bash
docker stop kafka-2
```

Only one broker remains available.

```text
ISR = 1
min.insync.replicas = 2
```

A new write with `acks=all` can therefore no longer be validated: there are not enough synchronized replicas.

## 5. Restart the broker

```bash
docker start kafka-2
```

The cluster can synchronize the replicas again.

## Summary

```text
3 brokers
   ↓
Stop kafka-1
   ↓
2 brokers → write OK ✅
   ↓
Start kafka-1
   ↓
Stop kafka-2
   ↓
1 broker → write rejected ❌
   ↓
Start kafka-2
   ↓
Resynchronization ✅
```
