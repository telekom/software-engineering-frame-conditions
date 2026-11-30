# Observability

|   | 1. Big Challenges | 2. Baseline | 3. Intermediate | 4. Advanced | 5. Expert |
| - | -------------- | -------- | ------------ | -------- | ------ |
| [Logs](guidance.md#logs) | No common logging rules or structure | Logging rules and log levels are defined | correlation ids are used | logs are machine readable | unique log ids are used |
| [Traces](guidance.md#traces) | No tracing is supported | Manual collection of traces is generally possible | Manual collection of traces is supported in the production environment | Automatic collection of important traces in development and test environment | Optional automatic collection of various traces is supported in the production environment |
| [Metrics](guidance.md#metrics) | No metrics are published | Basic operating system / environment provided metrics are published | | Basic application specific metrics are collected | Metrics of the overall system including performance and resource usage are provided |
