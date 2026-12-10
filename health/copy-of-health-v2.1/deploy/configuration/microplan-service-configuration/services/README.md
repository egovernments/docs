# Services

Microplanning is implemented as a small set of backend services. They own plan configuration, census inputs, and resource estimation outputs. Use this section to understand each service’s APIs, Kafka topics, and deployment knobs.

### Services in scope

* [Plan Service](https://app.gitbook.com/s/mb5VUHEnO0msarLMPz6q/deploy/configuration/microplan-service-configuration/services/plan-service): plan configuration and microplan lifecycle.
* [Resource Generator Service](https://app.gitbook.com/s/mb5VUHEnO0msarLMPz6q/deploy/configuration/microplan-service-configuration/services/resource-generator-service): parse uploads, run formulas, and orchestrate creation flows.
* [Census Service](https://app.gitbook.com/s/mb5VUHEnO0msarLMPz6q/deploy/configuration/microplan-service-configuration/services/census-service): store, validate, and approve population datasets.
