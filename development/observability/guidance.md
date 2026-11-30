# Guidance
This page contains some guidance on how to improve in the area of observability of a system

## What is observability
> Observability is the ability to measure the internal states of a system by examining its outputs. A system is considered “observable” if the current state can be estimated by only using information from outputs [...].
See [here](https://www.splunk.com/en_us/data-insider/what-is-observability.html)

Note that observability and monitoring go hand in hand. Observability partly depends on monitoring capability. Observability uses the data like
logs, traces and metrics collected by monitoring.
Observability means that using this data to make the state of an systen transparent to gain insight on how to improve it.
You should always keep in mind that the degree of observability depends on many factors. For example:
* Am I the owner of all parts of a system. For example: If using externallly supplied system I might not have the ability to harmonize logging statements
* Do the technologies used in the system allow for producing consistent monitoring data. For example: Having parts of a system run as Cobol on a mainframe might significantly decrease an overall system observability

## Logs
### Define logging rules
Rules which are applied during development help a later analysis. For example the rule "No error no log" or "Always log an incomig request" can help harmonizing log statements.
### Define log level categories
Throught the system log levels should be used to categorize messages in a consistent way. This helps in automatically evaluating the severity of a message.
### Use correlation ids
Using correlation ids to follow the flow of a request throught a distributed systems. This also helps searching for related messages.
### Machine readable logs
Using the same structure for all log messages helps parsing the log messages. For example agreeing on putting the timestamp of the event as the first column of a message or generally using json based logging. A consistent structure of all logs aids the integration of observability tools.
### Use unique log ids
Using uniqe Ids for each log statement can help observability by making the catgorization of log messages easier and define actions based on their occurance. As an alternative additional fields categorizing the specific log message help a later analysis. For example fields like "Component" (e.g. database).

## Traces
Compared to logs -which usually are event-triggered-, traces enclose more detailed information and a wider scope with the goal of following a program’s or system’s flow / process. For example "Tracing a user request’s flow throughout the different functions of a program or possibly an entire distributed system" is a common technique to detect bugs or areas of optimization.
Tracing of the application may include the input, output, and interaction of the application including, but not limited to,
* network traffic (collected via `tcpdump` or similar tools),
* system call tracing (collected via `strace`, `dtrace`, or similar tools),
* http/sip/etc. traffic tracing collected at a reverse proxy through logs or similar means,
* core / heap dumps collected by the system or runtime at specific points (automatically or manually), and
* APM (application performance management) systems to provide call traces, interaction overview with partner systems, and various metrics (Dynatrace is an example of such a tool).

This information may help to find and analyze problems and making the internal state of the system more obvious.  This information are particular useful for root cause analysis and post mortems.

## Metrics
Metrics published by applications and scrapped by monitoring system may also contain information to increase the systems observability. For example resource consumptions can be collected from the various parts of a systems. Note that metrics can also be deducted from logs. 
