This contains a list of references that are useful when implementing the Apache Kafka protocol.

# Clients / Protocol Implementations
There are not THAT many actual client implementations, most of them are wrappers around `librdkafka`.

| Name                  | Language    | Source Code                                       |
| --------------------- | ----------- | ------------------------------------------------- |
| Apache Kafka          | Java, Scala | <https://github.com/apache/kafka>                 |
| librdkafka            | C           | <https://github.com/edenhill/librdkafka>          |
| Sarama                | Go          | <https://github.com/Shopify/sarama>               |
| franz-go              | Go          | <https://github.com/twmb/franz-go>                |
| kafka-rust            | Rust        | <https://github.com/kafka-rust/kafka-rust>        |
| kafka-protocol-rs     | Rust        | <https://github.com/tychedelia/kafka-protocol-rs> |
| Marwes/kafka-protocol | Rust        | <https://github.com/Marwes/kafka-protocol>        |
| Wireshark             | C           | <https://github.com/wireshark/wireshark>          |


# Brokers

| Name            | Language    | Source Code                                 | Notes                                     |
| ----------------| ----------- | ------------------------------------------- | ----------------------------------------- |
| Apache Kafka    | Java, Scala | <https://github.com/apache/kafka>           |                                           |
| Redpanda        | C++         | <https://github.com/redpanda-data/redpanda> |                                           |
| Kafka-on-Pulsar | Java        | <https://github.com/streamnative/kop>       | Uses Apache Kafka protocol implementation |


# Documents

| Name                                   | Link                                               |
| -------------------------------------- | -------------------------------------------------- |
| Apache Kafka Documentation -- Messages | <https://kafka.apache.org/documentation/#messages> |
| Kafka Protocol Guide                   | <https://kafka.apache.org/protocol>                |

## KIPs
KIPs (Kafka Improvement Proposals) that are important:

- [KIP-32: Add timestamps to Kafka message](https://cwiki.apache.org/confluence/display/KAFKA/KIP-32+-+Add+timestamps+to+Kafka+message)
- [KIP-74: Add Fetch Response Size Limit in Bytes](https://cwiki.apache.org/confluence/display/KAFKA/KIP-74%3A+Add+Fetch+Response+Size+Limit+in+Bytes)
- [KIP-79: ListOffsetRequest/ListOffsetResponse v1 and add timestamp search methods to the new consumer](https://cwiki.apache.org/confluence/pages/viewpage.action?pageId=65868090)
- [KIP-98: Exactly Once Delivery and Transactional Messaging](https://cwiki.apache.org/confluence/display/KAFKA/KIP-98+-+Exactly+Once+Delivery+and+Transactional+Messaging)
- [KIP-482: The Kafka Protocol should Support Optional Tagged Fields](https://cwiki.apache.org/confluence/display/KAFKA/KIP-482%3A+The+Kafka+Protocol+should+Support+Optional+Tagged+Fields)

## Related
Related information that is indirectly part of the protocol (or our interpretation of it):

- [Exponential Backoff And Jitter](https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/)
- [Java CRC32C](https://docs.oracle.com/javase/9/docs/api/java/util/zip/CRC32C.html)
- [Varint](https://developers.google.com/protocol-buffers/docs/encoding?csw=1#varints)