This contains a list of references that are useful when implementing the Apache Kafka protocol.

# Clients / Protocol Implementations
There are not THAT many actual client implementations, most of them are wrappers around `librdkafka`.

| Name                  | Language    | Source Code                                       |
| --------------------- | ----------- | ------------------------------------------------- |
| Apache Kafka          | Java, Scala | <https://github.com/apache/kafka>                 |
| librdkafka            | C           | <https://github.com/edenhill/librdkafka>          |
| Sarama                | Go          | <https://github.com/Shopify/sarama>               |
| kafka-rust            | Rust        | <https://github.com/kafka-rust/kafka-rust>        |
| kafka-protocol-rs     | Rust        | <https://github.com/tychedelia/kafka-protocol-rs> |
| Marwes/kafka-protocol | Rust        | <https://github.com/Marwes/kafka-protocol>        |


# Brokers

| Name            | Language    | Source Code                                 | Notes                                     |
| ----------------| ----------- | ------------------------------------------- | ----------------------------------------- |
| Apache Kafka    | Java, Scala | <https://github.com/apache/kafka>           |                                           |
| Redpanda        | C++         | <https://github.com/redpanda-data/redpanda> |                                           |
| Kafka-on-Pulsar | Java        | <https://github.com/streamnative/kop>       | Uses Apache Kafka protocol implementation |