## Kafka

Kafka is often used in real-time streaming data architectures to provide real-time analytics. Since Kafka is a fast, scalable, durable, and fault-tolerant publish-subscribe messaging system, Kafka is used in use cases where JMS, RabbitMQ, 
and AMQP may not even be considered due to volume and responsiveness.
**Kafka has higher throughput, reliability, and replication characteristics, which makes it applicable for things like tracking service calls (tracks every call) or tracking IoT sensor data where a traditional MOM might not be considered.**

## Why Is Kafka So Popular?
Kafka has operational simplicity. Kafka is easy to set up and use, and it is easy to figure out how Kafka works. However, the main reason Kafka is very popular is its excellent performance.**It is stable, provides reliable durability, has a flexible publish-subscribe/queue that scales well with N-number of consumer groups, has robust replication, provides producers with tunable consistency guarantees, and it provides preserved ordering at the shard level (i.e. Kafka topic partition)**.

In addition, Kafka works well with systems that have data streams to process and enable those systems to aggregate, transform, and load into other stores. But none of those characteristics would matter if Kafka was slow.

## Architecture

![Kafka Architecture](http://cloudurable.com/images/kafka-architecture-core-kafka.svg)

![Zookeeper](http://cloudurable.com/images/kafka-architecture-kafka-zookeeper-coordination.png)