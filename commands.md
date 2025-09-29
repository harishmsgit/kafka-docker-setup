# Kafka Docker Setup Commands

## Table of Contents
- [Introduction](#introduction)
- [Topics](#topics)
  - [Create a New Topic](#create-a-new-topic)
  - [List Topics](#list-topics)
  - [Describe a Topic](#describe-a-topic)
  - [Delete a Topic](#delete-a-topic)
- [Producer](#producer)
  - [Produce Messages](#produce-messages)
  - [Set Acknowledgement Level](#set-acknowledgement-level)
- [Consumer](#consumer)
  - [Consume from a Topic](#consume-from-a-topic)
  - [Consume from the Beginning](#consume-from-the-beginning)
  - [With a Consumer Group](#with-a-consumer-group)
- [Consumer Groups](#consumer-groups)
  - [List All Consumer Groups](#list-all-consumer-groups)
  - [Describe a Consumer Group](#describe-a-consumer-group)
  - [Reset Consumer Group Offset](#reset-consumer-group-offset)
  - [Delete a Consumer Group](#delete-a-consumer-group)
- [KRaft (Kafka Raft Metadata Mode)](#kraft-kafka-raft-metadata-mode)
  - [Describe KRaft Metadata](#describe-kraft-metadata)
  - [Dump Log File for Debugging](#dump-log-file-for-debugging)

---

## Introduction

This guide provides useful commands for working with Apache Kafka in a Docker environment. It covers topics, producers, consumers, consumer groups, and KRaft mode.

---

## Topics

### Create a New Topic
```sh
kafka-topics.sh --create --topic <TOPIC_NAME> --bootstrap-server localhost:9092
```
By default, partitions and replication factor are set to 1. To specify these values:
```sh
kafka-topics.sh --create --topic <TOPIC_NAME> --bootstrap-server localhost:9092 --partitions 1 --replication-factor 1
```

### List Topics
```sh
kafka-topics.sh --list --bootstrap-server localhost:9092
```

### Describe a Topic
```sh
kafka-topics.sh --describe --topic <TOPIC_NAME> --bootstrap-server localhost:9092
```

### Delete a Topic
```sh
kafka-topics.sh --delete --topic <TOPIC_NAME> --bootstrap-server localhost:9092
```

---

## Producer

### Produce Messages
```sh
kafka-console-producer.sh --topic <TOPIC_NAME> --bootstrap-server localhost:9092
```
> **Note:** If the topic does not exist, Kafka creates it with default partitions and replication factor (see `kafka/config/server.properties` to change defaults).

### Set Acknowledgement Level
```sh
kafka-console-producer.sh --topic <TOPIC_NAME> --bootstrap-server localhost:9092 --producer-property acks=all
```

---

## Consumer

### Consume from a Topic
```sh
kafka-console-consumer.sh --topic <TOPIC_NAME> --bootstrap-server localhost:9092
```

### Consume from the Beginning
```sh
kafka-console-consumer.sh --topic <TOPIC_NAME> --bootstrap-server localhost:9092 --from-beginning
```

### With a Consumer Group
```sh
kafka-console-consumer.sh --topic <TOPIC_NAME> --bootstrap-server localhost:9092 --group <CONSUMER_GROUP>
```

---

## Consumer Groups

### List All Consumer Groups
```sh
kafka-consumer-groups.sh --bootstrap-server localhost:9092 --list
```

### Describe a Consumer Group
```sh
kafka-consumer-groups.sh --bootstrap-server localhost:9092 --describe --group <CONSUMER_GROUP>
```
Shows current offset, lag, and log offset.

### Reset Consumer Group Offset

For a specific topic:
```sh
kafka-consumer-groups.sh --bootstrap-server localhost:9092 --group <CONSUMER_GROUP> --reset-offsets --to-earliest --execute --topic <TOPIC_NAME>
```
For all topics:
```sh
kafka-consumer-groups.sh --bootstrap-server localhost:9092 --group <CONSUMER_GROUP> --reset-offsets --to-earliest --execute --all-topics
```
Shift offset by -2 (backward):
```sh
kafka-consumer-groups.sh --bootstrap-server localhost:9092 --group <CONSUMER_GROUP> --reset-offsets --shift-by -2 --execute --all-topics
```
> Positive numbers shift forward; negative shift backward.

### Delete a Consumer Group
```sh
kafka-consumer-groups.sh --bootstrap-server localhost:9092 --delete --group <CONSUMER_GROUP>
```
> **Note:** You can’t delete a consumer group when it is active.

---

## KRaft (Kafka Raft Metadata Mode)

### Describe KRaft Metadata
```sh
kafka-metadata-quorum.sh --bootstrap-server localhost:9092 describe --status
```

### Dump Log File for Debugging
```sh
kafka-dump-log.sh --cluster-metadata-decoder --files <PATH_TO_LOG_FILE>
```

---