---
metaLinks:
  alternates:
    - >-
      https://app.gitbook.com/s/egsIWleSdyH9rMLJ8ShI/guides/developer-guide/backend-developer-guide/section-2-integrate-persister-and-kafka/add-kafka-configuration
---

# Add Kafka Configuration

## **Overview**

Follow the steps detailed below to add the Kafka configurations.

## **Steps**

Add the below code in application.properties to configure Kafka.

```properties
# BTR config
btr.kafka.create.topic=save-bt-application
btr.kafka.update.topic=update-bt-application
btr.default.offset=0
btr.default.limit=10
btr.search.max.limit=50
```
