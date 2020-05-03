The Kafka Topology Builder allows you to use a gitops approach to handle access control automatically, giving users with role based implementation. If you add roles based on:

```yaml
projects:
  - name: "foo"
    zookeepers: []
    consumers:
      - principal: "User:63002"
    producers:
      - principal: "User:63002"
    streams:
      - principal: "User:63002"
        topics:
          read:
            - "topicA"
            - "topicB"
          write:
            - "topicC"
            - "topicD"
    connectors:
      - principal: "User:63002"
        topics:
          read:
            - "topicA"
            - "topicB"
      - principal: "User:63002"
        topics:
          write:
            - "topicC"
            - "topicD"
```

* _consumers_ and _producers_ for granting access to vanilla kafka clients.
* _streams_: for applications based on Kafka Streams.
* _connectors_: for usage based on Kafka Connectors.

More roles are coming for example for Confluent Control Center or KSQLDB.