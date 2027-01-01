# OpenTelemetry & Observability — Complete Engineering Notes

> A practical, implementation-oriented reference for understanding, instrumenting, collecting, exporting, and debugging telemetry in distributed applications.
>
> **Scope:** observability fundamentals, telemetry signals, instrumentation, OpenTelemetry architecture, Java SDK, metrics, traces, logs, context propagation, baggage, Collector, pipelines, deployment patterns, reliability, and troubleshooting.

![OpenTelemetry logo](https://opentelemetry.io/img/logos/opentelemetry-horizontal-color.svg)

---

## Table of contents

1. [Observability fundamentals](#1-observability-fundamentals)
2. [Monitoring vs observability](#2-monitoring-vs-observability)
3. [Telemetry signals](#3-telemetry-signals)
4. [Reliability metrics](#4-reliability-metrics)
5. [OpenTelemetry overview](#5-opentelemetry-overview)
6. [Instrumentation](#6-instrumentation)
7. [OpenTelemetry architecture](#7-opentelemetry-architecture)
8. [Metrics in depth](#8-metrics-in-depth)
9. [Distributed tracing](#9-distributed-tracing)
10. [Context propagation and baggage](#10-context-propagation-and-baggage)
11. [Logs and log correlation](#11-logs-and-log-correlation)
12. [Profiling](#12-profiling)
13. [Semantic conventions](#13-semantic-conventions)
14. [OpenTelemetry Collector](#14-opentelemetry-collector)
15. [Collector configuration and pipelines](#15-collector-configuration-and-pipelines)
16. [Deployment patterns: agent and gateway](#16-deployment-patterns-agent-and-gateway)
17. [Reliability, performance, and data loss](#17-reliability-performance-and-data-loss)
18. [Debugging and maintenance](#18-debugging-and-maintenance)
19. [End-to-end Java example](#19-end-to-end-java-example)
20. [Production checklist](#20-production-checklist)
21. [Quick revision sheet](#21-quick-revision-sheet)

---

# 1. Observability fundamentals

## 1.1 What is observability?

Observability is the ability to understand the internal state and behaviour of a system by examining the outputs it produces.

In software systems, we cannot always inspect every internal operation while an application is running. Instead, we collect external evidence—telemetry—and use it to infer what is happening inside the system.

For example, suppose an API becomes slow:

- Is the application CPU-bound?
- Is a database query taking too long?
- Is a downstream service unavailable?
- Is a particular endpoint receiving more traffic?
- Is the application waiting on a network call?

Observability helps answer these questions using measurements, events, and request execution information.

A useful mental model:

```
Application internals
       |
       | produces telemetry
       v
Metrics + Logs + Traces + Profiles
       |
       v
Collection and correlation
       |
       v
Backend / query / visualization
       |
       v
Understand system behaviour
```

## 1.2 Functional and non-functional requirements

System requirements are commonly divided into two categories.

### Functional requirements

Describe what the system must do.

Examples:

- Authentication and authorization.
- Store and retrieve data.
- Expose APIs.
- Process payments.
- Send notifications.
- Communicate with other services.

### Non-functional requirements (NFRs)

Describe how well the system must perform and the constraints under which it operates.

| Requirement | Meaning | Example |
|---|---|---|
| Reliability | Performs correctly over time | Requests complete without unexpected failures |
| Performance | Responds within acceptable limits | API p95 latency below 300 ms |
| Availability | Remains accessible | 99.9% monthly availability |
| Scalability | Handles changing load | Supports 10x request volume |
| Maintainability | Easy to understand and modify | Clear logs and modular code |
| Portability | Runs across environments | Same service can run in different cloud environments |
| Security | Protects systems and data | Authentication, encryption, access control |
| Stability | Behaves consistently | No unexpected crashes under normal load |

Observability is particularly important for verifying non-functional requirements.

For example, a service may return correct responses (functional correctness) but still violate its performance objective because its p99 latency is too high.

## 1.3 Observability versus simply collecting data

Collecting telemetry is not automatically the same as having useful observability.

Useful observability requires:

1. Appropriate instrumentation.
2. Meaningful names and attributes.
3. Sufficient context.
4. Reliable telemetry delivery.
5. Queryable and correlated signals.
6. The ability to investigate unexpected behaviour.

A million unstructured log messages may be less useful than a small set of well-designed metrics and traces.

---

# 2. Monitoring vs observability

Monitoring and observability are related, but they solve different problems.

## 2.1 Monitoring

Monitoring continuously checks known conditions and alerts when a predefined threshold or rule is violated.

Examples:

- CPU usage exceeds 90%.
- HTTP 5xx error rate exceeds 5%.
- Database connection pool is exhausted.
- Memory usage remains above a threshold.

Monitoring answers:

**Are known conditions healthy or unhealthy?**

## 2.2 Observability

Observability helps investigate why a system behaves unexpectedly, including situations that were not anticipated when dashboards and alerts were created.

It uses correlated telemetry to explore unknown failure modes.

Observability answers:

**Why is the system behaving this way?**

| Dimension | Monitoring | Observability |
|---|---|---|
| Primary purpose | Detect known problems | Investigate system behaviour |
| Questions | Predefined | Exploratory |
| Failure patterns | Known failure conditions | Unknown or unexpected conditions |
| Data | Often aggregated metrics and health checks | Metrics, logs, traces and other context |
| Output | Dashboards and alerts | Investigation and root-cause understanding |

### Example

Imagine an e-commerce API.

A monitoring alert tells us:

```text
checkout_api_p95_latency > 2 seconds
```

This tells us that the checkout API is slow.

Observability lets us inspect a slow request and discover:

```
checkout-api
    |
    +-- validate-cart       20 ms
    |
    +-- inventory-service  110 ms
    |
    +-- payment-service   1850 ms  <-- bottleneck
    |
    +-- save-order          15 ms
```

The payment service is responsible for most of the delay.

**Important:** Monitoring is not obsolete when observability is introduced. Monitoring detects and alerts; observability supports deeper investigation.

---

# 3. Telemetry signals

Telemetry is the automated collection and transmission of measurements or events from a system to another location for monitoring, analysis, and storage.

Telemetry can be collected from applications, operating systems, databases, containers, and infrastructure.

The principal OpenTelemetry signals are:

- Metrics
- Traces
- Logs

Profiling is another useful observability capability, but it is not one of the three stable core signals traditionally grouped under the OpenTelemetry signals model.

## 3.1 Metrics

Metrics are numerical measurements recorded over time.

Examples:

- Number of HTTP requests.
- Request duration.
- CPU utilization.
- Memory usage.
- Database connection count.

Example:

```text
http.server.request.duration = 0.245 seconds
http.server.active_requests = 12
process.runtime.jvm.memory.used = 524288000 bytes
```

Metrics are useful for understanding trends, rates, distributions, and system health.

## 3.2 Logs

Logs are records of events that occurred inside an application.

Example:

```json
{
  "timestamp": "2027-01-01T10:15:30Z",
  "severity": "ERROR",
  "message": "Payment processing failed",
  "order.id": "ORD-1042",
  "service.name": "payment-service"
}
```

Logs help explain what happened at a particular point in execution.

## 3.3 Traces

A trace represents the journey of a request through one or more operations, potentially across multiple services.

A trace consists of spans. Each span represents an operation and carries timing and contextual information.

Example:

```
Trace: checkout request
|
+-- API Gateway                 300 ms
    |
    +-- Checkout Service        280 ms
        |
        +-- Inventory Service    80 ms
        |
        +-- Payment Service     170 ms
        |
        +-- Database             20 ms
```

Traces are particularly useful for identifying latency and dependency problems.

## 3.4 Profiles

Profiling samples or records where a program spends its execution resources.

Examples:

- CPU time spent in a method.
- Memory allocation hot spots.
- Lock contention.
- Expensive call stacks.

Profiles help answer questions such as:

- Which method consumes the most CPU?
- Which code path allocates too much memory?
- Where is the application spending execution time?

## 3.5 How the signals complement each other

Consider a sudden increase in API latency.

| Signal | Question it helps answer |
|---|---|
| Metrics | When did latency increase? How many requests are affected? |
| Traces | Which operation or downstream service is slow? |
| Logs | What error or event occurred during that request? |
| Profiles | Which code path is consuming CPU or memory? |

A practical investigation:

1. A latency metric reveals a spike.
2. A trace identifies a slow database operation.
3. A correlated log reveals a connection timeout.
4. A profile helps determine whether application-side processing is also expensive.

The signals are most powerful when they share resource attributes and request context.

---

# 4. Reliability metrics

Reliability metrics help quantify how frequently failures occur and how quickly a system detects and recovers from them.

## 4.1 Failure lifecycle

A simplified incident lifecycle:

```
Failure occurs
     |
     v
Failure is detected
     |
     v
Investigation begins
     |
     v
Service is repaired
     |
     v
Another failure may occur
```

The following metrics describe different parts of this lifecycle.

## 4.2 MTTD — Mean Time to Detect

Average time between a failure occurring and the failure being detected.

[
MTTD = rac{sum 	ext{Detection delay}}{	ext{Number of incidents}}
]

Example:

Three failures were detected after 2, 4, and 6 minutes.

[
MTTD = rac{2+4+6}{3}=4	ext{ minutes}
]

Lower MTTD generally means failures are detected faster.

## 4.3 MTTR — Mean Time to Repair / Restore

MTTR has several interpretations in industry, including mean time to repair and mean time to restore. State which definition is being used in a report.

For mean time to restore, measure the interval from failure or service impact until service is restored.

[
MTTR = rac{sum 	ext{Restoration time}}{	ext{Number of incidents}}
]

Lower restoration time generally means faster recovery.

## 4.4 MTBF — Mean Time Between Failures

Average operating time between successive failures of a repairable system.

[
MTBF = rac{	ext{Total operating time}}{	ext{Number of failures}}
]

Example: A service operates for 1,000 hours and experiences 5 failures.

[
MTBF = rac{1000}{5}=200	ext{ hours}
]

Higher MTBF generally indicates failures occur less frequently.

## 4.5 MTTF — Mean Time to Failure

Average expected operating time until a non-repairable item fails, or until its first failure in the context being measured.

[
MTTF = rac{	ext{Total operating time}}{	ext{Number of items}}
]

MTTF is commonly used for components that are replaced rather than repaired.

### Comparison

| Metric | Measures | Direction generally desired |
|---|---|---|
| MTTD | Time to detect a failure | Lower |
| MTTR | Time to repair or restore | Lower |
| MTBF | Operating time between failures | Higher |
| MTTF | Expected time until failure | Higher |

These are reliability concepts, not OpenTelemetry-specific metrics. OpenTelemetry can collect the measurements used to calculate them.

---

# 5. OpenTelemetry overview

## 5.1 What is OpenTelemetry?

OpenTelemetry (OTel) is an open-source, vendor-neutral observability framework for generating, collecting, processing, and exporting telemetry.

It provides APIs, SDKs, instrumentation libraries, semantic conventions, and a Collector.

OpenTelemetry is a telemetry framework—not an observability backend.

It does not, by itself, provide a complete long-term metrics database, tracing UI, or log analytics platform. Telemetry is exported to compatible backends.

![OpenTelemetry documentation](https://opentelemetry.io/img/logos/opentelemetry-horizontal-color.svg)

Official documentation: https://opentelemetry.io/docs/

## 5.2 Origin and ecosystem

OpenTelemetry was formed by combining:

- OpenTracing
- OpenCensus

The project brought tracing and metrics instrumentation efforts together into a common ecosystem. Logs support was subsequently developed as part of the broader telemetry model.

The key idea is to avoid vendor-specific instrumentation in every application.

Instead of writing separate instrumentation for every monitoring vendor, an application can use OpenTelemetry APIs and export telemetry to compatible systems.

## 5.3 What OpenTelemetry provides

| Component | Responsibility |
|---|---|
| API | Interfaces used by application code |
| SDK | Implements recording, processing, sampling, and export behaviour |
| Instrumentation libraries | Automatically or manually instrument frameworks and libraries |
| Semantic conventions | Standard names and meanings for telemetry attributes |
| Collector | Receives, processes, and exports telemetry |
| OTLP | Standard protocol for transporting telemetry |

## 5.4 What OpenTelemetry does not provide

OpenTelemetry does not automatically provide:

- A complete monitoring dashboard.
- A permanent telemetry storage database.
- A full alert management platform.
- A tracing visualization interface.
- An application-specific incident response workflow.

Those responsibilities generally belong to observability backends and related tools.

## 5.5 Why vendor neutrality matters

Suppose an application initially exports telemetry to Backend A. Later, the organization moves to Backend B.

With vendor-specific instrumentation, the application may require substantial code changes.

With OpenTelemetry, the application can retain its instrumentation and change the exporter or Collector pipeline.

This reduces vendor coupling.

---

# 6. Instrumentation

## 6.1 What is instrumentation?

Instrumentation is the process of adding measurement and observation capabilities to an application or system.

It allows the application to produce telemetry about its behaviour.

Instrumentation may involve:

- Adding sensors or probes.
- Using existing instrumentation libraries.
- Embedding instrumentation code.
- Attaching agents.
- Collecting operating-system or runtime measurements.

The purpose is to expose useful information without changing the application's intended business behaviour.

## 6.2 Automatic instrumentation

Automatic instrumentation captures telemetry with minimal changes to application source code.

It often works through runtime agents, framework integrations, or bytecode instrumentation.

For Java, the OpenTelemetry Java agent can instrument supported libraries and frameworks.

Typical command:

```bash
java -javaagent:/path/to/opentelemetry-javaagent.jar \
  -Dotel.service.name=order-service \
  -Dotel.exporter.otlp.endpoint=http://localhost:4318 \
  -jar application.jar
```

The agent can automatically instrument supported HTTP frameworks, database clients, and other libraries.

**Important:** Automatic instrumentation coverage depends on the framework, library, version, and agent support. It does not automatically understand every custom business operation.

## 6.3 Zero-code instrumentation

Zero-code instrumentation means adding observability capabilities without manually inserting instrumentation statements throughout application source code.

For Java, the Java agent is a common example.

The application is launched with an agent, which can instrument supported libraries at runtime.

Conceptual flow:

```
Java application starts
        |
        v
OpenTelemetry Java agent loads
        |
        v
Supported framework/library calls are instrumented
        |
        v
Spans and metrics are generated
        |
        v
Telemetry is exported
```

### Common techniques

**Bytecode manipulation**

The runtime representation of Java classes is transformed so that additional behaviour can be executed around selected operations.

**Monkey patching**

In dynamic-language environments, existing functions or methods can be wrapped or replaced to add instrumentation. This is not the same mechanism as Java bytecode instrumentation.

**eBPF**

Extended Berkeley Packet Filter allows programs to run in a controlled environment in the Linux kernel. It can support low-level observability of system and network behaviour.

eBPF-based observability can reduce the need to modify application source code, but it has different visibility and context limitations compared with application-level instrumentation.

## 6.4 Code-based instrumentation

Code-based instrumentation means explicitly adding OpenTelemetry API calls to application code.

Use it when you need visibility into custom business logic that automatic instrumentation cannot understand.

Examples:

- Order validation.
- Fraud checks.
- AI model inference.
- Custom workflow execution.
- Business-specific counters.

Conceptual Java example:

```java
Span span = tracer.spanBuilder("order.validate").startSpan();

try (Scope scope = span.makeCurrent()) {
    validateOrder(order);
    span.setAttribute("order.id", order.id());
    span.setStatus(StatusCode.OK);
} catch (Exception exception) {
    span.recordException(exception);
    span.setStatus(StatusCode.ERROR);
    throw exception;
} finally {
    span.end();
}
```

The exact imports and initialization depend on the OpenTelemetry SDK setup.

## 6.5 Automatic vs manual instrumentation

| Dimension | Automatic | Manual |
|---|---|---|
| Source changes | Usually minimal | Requires code changes |
| Setup | Agent or integration | API and SDK initialization |
| Framework visibility | Often strong for supported libraries | Controlled by developer |
| Business logic visibility | Limited unless supported | Can be precise |
| Maintenance | Agent and library compatibility | Application code maintenance |
| Best use | HTTP, database, messaging instrumentation | Custom business operations |

In production, combining both approaches is common.

## 6.6 Instrumentation design considerations

- Avoid recording secrets, passwords, tokens, or sensitive personal data.
- Avoid high-cardinality metric attributes such as unique user IDs.
- Use stable operation names.
- Record errors with useful context.
- Avoid creating redundant spans for every trivial method.
- Check instrumentation overhead.
- Verify that context is propagated across asynchronous boundaries.

---

# 7. OpenTelemetry architecture

## 7.1 High-level architecture

OpenTelemetry instrumentation generates telemetry inside the application. The SDK processes the data and exporters send it to a destination.

```mermaid
flowchart TD
    A[Application] --> B[Instrumentation API]
    B --> C[OpenTelemetry SDK]
    C --> D[Processor / Reader]
    D --> E[Exporter]
    E --> F[OpenTelemetry Collector]
    F --> G[Observability Backend]
```

The Collector is optional. Applications can export directly to a backend, but a Collector is often useful in production.

## 7.2 API, SDK, and exporter

### API

The API defines the interfaces used by application code.

For example, a developer obtains a tracer and creates spans through the API.

### SDK

The SDK implements the API and controls how telemetry is recorded and processed.

It handles responsibilities such as:

- Resource association.
- Span processing.
- Sampling.
- Metric readers.
- Export scheduling.
- Export configuration.

### Exporter

An exporter sends telemetry to a destination using a supported format or protocol.

Examples include OTLP exporters for traces, metrics, and logs.

## 7.3 Resource

A Resource describes the entity producing telemetry.

Examples of resource attributes:

```text
service.name = checkout-service
service.version = 1.4.2
deployment.environment.name = production
host.name = app-node-01
```

Resource attributes identify the service or process. They are not the same as attributes describing an individual request.

A Resource is generally configured once and associated with telemetry from that provider.

## 7.4 Instrumentation scope

Instrumentation scope identifies the instrumentation library or component that produced telemetry.

It commonly includes a name and may include a version and schema URL.

Example:

```text
scope.name = com.example.checkout
scope.version = 1.2.0
```

Do not confuse:

- **Resource:** who produced the telemetry?
- **Instrumentation scope:** which instrumentation component produced it?
- **Span or metric attributes:** what was observed?

---

# 8. Metrics in depth

## 8.1 What is a metric?

A metric is a measurement collected at a point in time or aggregated over an interval.

OpenTelemetry metrics use instruments to record measurements.

The application creates instruments through a Meter obtained from a MeterProvider.

## 8.2 Metric architecture

```mermaid
flowchart TD
    A[Application] --> B[MeterProvider]
    B --> C[Meter]
    C --> D[Metric Instrument]
    D --> E[Measurements]
    E --> F[Metric Reader]
    F --> G[Metric Exporter]
    G --> H[Collector / Backend]
```

Typical lifecycle:

1. Initialize the MeterProvider.
2. Obtain a Meter.
3. Create instruments.
4. Record measurements.
5. A reader collects or aggregates measurements.
6. An exporter sends the resulting metric data.

## 8.3 Metric instrument types

### Counter

A Counter records a cumulative, non-decreasing quantity.

Use it for values that only increase.

Examples:

- Total HTTP requests.
- Total successful payments.
- Total bytes processed.

Java example:

```java
LongCounter requestCounter = meter
    .counterBuilder("app.requests")
    .setDescription("Total number of application requests")
    .setUnit("{request}")
    .build();

requestCounter.add(1);
```

A counter is not appropriate for a value that must decrease.

### UpDownCounter

An UpDownCounter records a quantity that can increase or decrease.

Examples:

- Number of active sessions.
- Number of in-flight jobs.
- Number of open connections.

```java
LongUpDownCounter activeRequests = meter
    .upDownCounterBuilder("app.active_requests")
    .setUnit("{request}")
    .build();

activeRequests.add(1);
// When request finishes:
activeRequests.add(-1);
```

### Gauge

A Gauge records a current value or observation that can move up or down.

Examples:

- CPU temperature.
- Current queue depth.
- Current memory usage.

In the OpenTelemetry API, observable gauges are commonly used for values obtained through callbacks.

A Gauge is not a cumulative counter.

### Histogram

A Histogram records a distribution of measurements.

It is useful for:

- Request duration.
- Response size.
- Database query duration.
- Message processing time.

Example:

```java
DoubleHistogram requestDuration = meter
    .histogramBuilder("app.request.duration")
    .setUnit("s")
    .build();

long start = System.nanoTime();
try {
    processRequest();
} finally {
    double seconds = (System.nanoTime() - start) / 1_000_000_000.0;
    requestDuration.record(seconds);
}
```

The backend can use histogram buckets to calculate distributions and percentiles, depending on the metric format and aggregation.

## 8.4 Synchronous and asynchronous instruments

Synchronous instruments record values when application code explicitly invokes them.

Examples:

- Counter.add()
- Histogram.record()
- UpDownCounter.add()

Asynchronous instruments use callbacks that are invoked during collection.

Example concept:

```java
meter.gaugeBuilder("app.queue.depth")
    .ofLongs()
    .buildWithCallback(measurement -> {
        measurement.record(queue.size());
    });
```

The callback is evaluated during collection, rather than every time a business operation modifies the queue.

## 8.5 Metric aggregation

Aggregation converts recorded measurements into useful metric data.

Examples:

- Sum of request counts.
- Average duration.
- Histogram bucket counts.
- Minimum and maximum values where supported.
- Last observed value for an observable instrument.

For a histogram, imagine these request durations in milliseconds:

```text
100, 120, 180, 250, 400, 900
```

With boundaries at 100, 200, 500, and 1000 ms, the histogram can report how many observations fall into each bucket.

This allows the backend to understand the distribution rather than only the average.

## 8.6 Metric cardinality

Cardinality refers to the number of distinct attribute combinations associated with a metric.

Bad example:

```java
counter.add(1, Attributes.of(
    stringKey("user.id"), userId
));
```

If millions of unique users are recorded, the metric may create an enormous number of time series.

Better example:

```java
counter.add(1, Attributes.of(
    stringKey("http.request.method"), "POST",
    stringKey("http.route"), "/orders",
    stringKey("http.response.status_code"), "200"
));
```

Prefer bounded, meaningful dimensions.

Use traces or logs for high-cardinality details when appropriate.

## 8.7 Metrics do not automatically preserve application state

A metric is a measurement, not a durable application-state store.

If the process restarts, in-memory aggregation state may be lost or reset. Exported cumulative values and backend handling depend on the temporality and implementation.

Do not use OpenTelemetry metrics as the source of truth for business transactions or financial records.

---

# 9. Distributed tracing

## 9.1 What is a trace?

A trace captures the execution path of a request across operations and services.

A trace is made up of spans. Spans are connected through parent-child relationships and trace context.

Example:

A customer places an order.

```mermaid
flowchart TD
    A[API Gateway] --> B[Order Service]
    B --> C[Inventory Service]
    B --> D[Payment Service]
    B --> E[Order Database]
```

Each operation can create a span. All related spans share a trace ID when context propagation works correctly.

## 9.2 Span

A span represents a unit of work.

A span generally includes:

- Name.
- Trace ID.
- Span ID.
- Parent span ID, when applicable.
- Start and end timestamps.
- Attributes.
- Events.
- Status.
- Span kind.

Example:

```text
Trace ID: 4bf92f3577b34da6a3ce929d0e0e4736
Span ID: 00f067aa0ba902b7
Parent Span ID: 7a085853722dc6d2
Name: payment.authorize
Start: 10:15:30.100
End:   10:15:30.450
Duration: 350 ms
Status: OK
```

## 9.3 Span kinds

Common span kinds describe the role of an operation:

| Kind | Meaning | Example |
|---|---|---|
| INTERNAL | Internal application operation | Validate order |
| SERVER | Handles an incoming request | HTTP server endpoint |
| CLIENT | Makes an outgoing request | HTTP client call |
| PRODUCER | Sends a message | Publish Kafka event |
| CONSUMER | Processes a message | Consume Kafka event |

These kinds help tracing tools interpret relationships between services.

## 9.4 Span events

Events are timestamped records associated with a span.

Example:

```text
Span: order.process

Event: inventory.check.started
Event: inventory.check.completed
Event: payment.authorization.failed
```

Events are useful for recording meaningful occurrences within an operation.

Do not create an event for every trivial line of code. Use logs or other mechanisms when a large volume of detailed records is needed.

## 9.5 Span links

A span link connects spans that are related but do not have a simple parent-child relationship.

A common example is batch processing.

One batch operation may process messages that originated from multiple independent traces. A new processing span can link to the originating message contexts.

Links are not equivalent to parent-child relationships.

## 9.6 Span status

A span can communicate whether an operation succeeded or failed.

Common statuses:

- UNSET
- OK
- ERROR

Use ERROR when an operation has failed in a way that should be represented as an error.

Do not automatically mark every HTTP 4xx response as an error without considering the operation's semantics. A rejected validation request may be expected behaviour.

## 9.7 Trace provider, tracer, and exporter

- **TracerProvider:** creates and configures tracers.
- **Tracer:** creates spans.
- **Span:** records one operation.
- **SpanProcessor:** processes ended spans.
- **SpanExporter:** exports span data.

Conceptual flow:

```
Application
    |
TracerProvider
    |
Tracer
    |
Start Span ----> End Span
                   |
                   v
              SpanProcessor
                   |
                   v
              SpanExporter
                   |
                   v
             Collector / Backend
```

---

# 10. Context propagation and baggage

## 10.1 Why context propagation is required

In distributed systems, one request may cross multiple services.

Each service may create its own spans. Without propagation, the tracing backend may show separate traces rather than one connected request.

Context propagation carries trace information between process boundaries.

Example:

```mermaid
sequenceDiagram
    participant Client
    participant Gateway
    participant Order
    participant Payment
    Client->>Gateway: HTTP request
    Gateway->>Order: Forward trace context
    Order->>Payment: Forward trace context
    Payment-->>Order: Response
    Order-->>Gateway: Response
    Gateway-->>Client: Response
```

## 10.2 W3C Trace Context

W3C Trace Context defines standard HTTP headers for propagating tracing context.

Important headers:

- `traceparent`
- `tracestate`

Example:

```http
traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01
tracestate: vendor=value
```

The traceparent contains:

```text
version - trace-id - parent-id - trace-flags
```

The trace ID identifies the overall trace. The parent ID identifies the current upstream span context. Trace flags communicate sampling-related information.

## 10.3 Propagators

A propagator injects context into outgoing carriers and extracts context from incoming carriers.

For HTTP, the carrier is commonly the set of request headers.

Conceptual flow:

```
Service A
  |
  | Inject trace context
  v
HTTP headers
  |
  | Network
  v
Service B
  |
  | Extract trace context
  v
Continue trace
```

Common propagation formats include W3C Trace Context and W3C Baggage.

## 10.4 Baggage

Baggage is contextual key-value data that can travel across service boundaries.

Example:

```text
tenant.id = tenant-42
deployment.environment = production
experiment.name = checkout-v2
```

Baggage can be useful when multiple services need the same contextual information.

Baggage is not automatically the same as a span attribute. Instrumentation or propagation logic may copy selected baggage values into telemetry attributes.

### Baggage vs attributes

| Feature | Baggage | Span/metric/log attributes |
|---|---|---|
| Purpose | Propagate context | Describe telemetry |
| Travels between services | Yes, when configured | Not automatically |
| Stored on telemetry | Not necessarily | Yes |
| Typical example | Tenant context | HTTP route or status code |

**Security warning:** Baggage may cross service boundaries. Do not put passwords, access tokens, secrets, or sensitive personal information in it.

## 10.5 Common context propagation failures

- Missing or mismatched propagator configuration.
- HTTP headers stripped by a proxy or load balancer.
- Context not passed into asynchronous tasks.
- Incorrect custom thread-pool handling.
- Different services using incompatible propagation formats.
- Manual context extraction or injection performed incorrectly.

Always inspect outgoing and incoming trace headers when a distributed trace is fragmented.

---

# 11. Logs and log correlation

## 11.1 What is a log?

A log is a record of an event produced by an application or infrastructure component.

OpenTelemetry supports a common log data model and mechanisms for integrating logs with the broader telemetry ecosystem.

OpenTelemetry does not require replacing an application's existing logging library.

Existing Java logging libraries include:

- SLF4J
- Logback
- Log4j 2
- java.util.logging

## 11.2 OpenTelemetry logging approach

An application can continue using an existing logging library and use an OpenTelemetry integration or bridge to connect log records with OpenTelemetry.

Conceptual architecture:

```mermaid
flowchart TD
    A[Application] --> B[Logging Framework]
    B --> C[Log Bridge / Appender]
    C --> D[OpenTelemetry LogRecord]
    D --> E[LogRecord Exporter]
    E --> F[Collector]
    F --> G[Log Backend]
```

The bridge or appender is responsible for translating or forwarding records into the OpenTelemetry log pipeline.

## 11.3 Why correlation matters

Imagine a trace shows that a payment operation failed.

Without correlation, an engineer must search logs manually using approximate timestamps and service names.

With trace correlation, a log can contain:

- Trace ID.
- Span ID.
- Service name.
- Timestamp.
- Severity.
- Error details.

This makes it easier to move from a trace to the logs associated with that request.

## 11.4 OpenTelemetry log record fields

Important fields in the OpenTelemetry log data model include:

| Field | Meaning |
|---|---|
| Timestamp | Time the event occurred |
| ObservedTimestamp | Time the event was observed by the collection system |
| TraceId | Associated trace identifier |
| SpanId | Associated span identifier |
| TraceFlags | Trace flags |
| SeverityText | Human-readable severity |
| SeverityNumber | Numeric severity |
| Body | Log message or structured body |
| Resource | Entity that produced the log |
| InstrumentationScope | Instrumentation source |
| Attributes | Additional event-specific key-value data |

### Example

```json
{
  "Timestamp": "2027-01-01T10:15:30Z",
  "SeverityText": "ERROR",
  "Body": "Payment authorization failed",
  "TraceId": "4bf92f3577b34da6a3ce929d0e0e4736",
  "SpanId": "00f067aa0ba902b7",
  "Resource": {
    "service.name": "payment-service"
  },
  "Attributes": {
    "order.id": "ORD-1042",
    "error.type": "PaymentTimeout"
  }
}
```

## 11.5 Structured logs vs arbitrary fields

Structured logs use predictable fields and types.

Good:

```json
{
  "event.name": "payment.authorization.failed",
  "order.id": "ORD-1042",
  "retry.count": 2
}
```

Less useful:

```text
"Payment failed for order ORD-1042 after retry number 2"
```

Human-readable messages are still useful, but structured attributes improve querying and aggregation.

---

# 12. Profiling

Profiling provides information about how an application uses resources while executing.

It is especially useful when metrics indicate high CPU or memory usage but do not identify the responsible code.

## 12.1 Application-level profiling

Application profiling can reveal:

- CPU hot spots.
- Expensive method calls.
- Allocation hot spots.
- Lock contention.
- Execution call stacks.

## 12.2 System-level profiling

System profiling can reveal resource behaviour at the operating-system level.

Examples:

- CPU scheduling.
- Kernel activity.
- Network behaviour.
- Process resource usage.

## 12.3 eBPF profiling

eBPF can provide low-level visibility with limited application changes.

It can be useful for observing workloads in production, but kernel compatibility, privileges, deployment model, and available symbol information matter.

Profiling support and maturity vary across tools and distributions. Verify the current support status of the particular OpenTelemetry profiling implementation before depending on it in production.

---

# 13. Semantic conventions

## 13.1 What are semantic conventions?

Semantic conventions define standard names, meanings, formats, and expected values for telemetry attributes.

They allow different instrumentation libraries and backends to interpret telemetry consistently.

Example: HTTP instrumentation should not invent unrelated names for the same concept in every service.

A standard attribute such as:

```text
http.request.method = GET
http.response.status_code = 200
url.path = /orders
```

makes telemetry easier to query consistently.

## 13.2 Why naming consistency matters

Suppose one service records:

```text
http.status = 500
```

Another records:

```text
status_code = 500
```

A third records:

```text
response.status = 500
```

These may represent the same concept, but dashboards and queries must handle each naming scheme separately.

Semantic conventions reduce this inconsistency.

## 13.3 Resource attributes and signal attributes

Examples:

**Resource attributes**

```text
service.name
service.version
deployment.environment.name
host.name
```

**Span or metric attributes**

```text
http.request.method
http.response.status_code
db.system.name
server.address
```

Use the current semantic convention for the relevant technology. Some conventions evolve and may have migration or stability notes.

## 13.4 Audience and adoption

Semantic conventions are intended for:

- OpenTelemetry SDK and instrumentation maintainers.
- Instrumentation library authors.
- Application developers.
- Observability engineers.
- SRE teams.

Instrumentation authors should follow applicable conventions. Application developers are strongly encouraged to use standard conventions rather than inventing new names without a reason.

---

# 14. OpenTelemetry Collector

## 14.1 What is the Collector?

The OpenTelemetry Collector is a vendor-neutral service that receives, processes, and exports telemetry.

It can run as an agent close to an application or as a centralized gateway.

It decouples application instrumentation from the details of telemetry backends.

## 14.2 Why use a Collector?

Without a Collector:

```
Application A ---> Backend A
Application B ---> Backend A
Application C ---> Backend A
```

Every application needs to know where and how to export telemetry.

With a Collector:

```
Application A --+
Application B --+--> Collector --> Backend A
Application C --+             --> Backend B
```

Advantages:

- Centralized export configuration.
- Backend credentials can be kept outside application code.
- Data can be filtered, transformed, or enriched.
- Batching and retry can be managed centrally.
- Applications can send telemetry to a local or nearby endpoint.
- One Collector can route data to multiple destinations.

## 14.3 Collector architecture

The main building blocks are:

1. Receivers
2. Processors
3. Exporters
4. Extensions
5. Service pipelines

```mermaid
flowchart LR
    A[Application / Host] --> B[Receivers]
    B --> C[Processors]
    C --> D[Exporters]
    D --> E[Observability Backend]
    X[Extensions] -. support .-> B
    X -. support .-> C
    X -. support .-> D
```

## 14.4 Receivers

Receivers accept telemetry from applications or other sources.

Examples:

- OTLP receiver.
- Prometheus receiver.
- Host metrics receiver.
- File log receiver.

A receiver can listen for telemetry or collect it by polling a source, depending on the receiver.

## 14.5 Processors

Processors modify, filter, batch, or otherwise process telemetry between receiving and exporting.

Examples:

- Batch processor.
- Memory limiter processor.
- Attributes processor.
- Resource processor.
- Filter processor.

A processor may:

- Add or remove attributes.
- Batch telemetry.
- Drop unwanted data.
- Enrich telemetry with resource information.
- Protect the Collector from excessive memory usage.

## 14.6 Exporters

Exporters send telemetry to destinations.

Examples:

- OTLP exporter.
- Debug exporter.
- Prometheus exporter.
- Vendor-specific exporters.

An exporter can send data to a backend or another Collector.

## 14.7 Extensions

Extensions add functionality to the Collector that is not necessarily part of a telemetry pipeline.

Examples include:

- Health check extension.
- Authentication extension.
- Performance profiling extension.

Extensions are enabled through the service configuration.

## 14.8 Connectors

Connectors join two pipelines. They can consume telemetry from one pipeline and emit telemetry into another.

They are useful for workflows that derive one signal or pipeline from another, such as routing or generating metrics from span data when supported by the configured connector.

Do not confuse connectors with exporters: an exporter sends data out of a pipeline, while a connector links Collector pipelines.

---

# 15. Collector configuration and pipelines

## 15.1 Configuration file

The Collector is commonly configured using YAML.

A configuration describes component instances and which components are enabled in the service.

Example:

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318

processors:
  memory_limiter:
    check_interval: 1s
    limit_mib: 512
  batch:
    timeout: 5s
    send_batch_size: 1024

exporters:
  debug:
    verbosity: basic

service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [memory_limiter, batch]
      exporters: [debug]
    metrics:
      receivers: [otlp]
      processors: [memory_limiter, batch]
      exporters: [debug]
    logs:
      receivers: [otlp]
      processors: [memory_limiter, batch]
      exporters: [debug]
```

This is an illustrative configuration. Available component names and configuration fields depend on the Collector distribution and version.

## 15.2 Pipeline

A pipeline defines how one telemetry signal flows through the Collector.

A pipeline contains:

```text
Receivers -> Processors -> Exporters
```

Each signal has its own pipeline:

- traces
- metrics
- logs

Example:

```mermaid
flowchart LR
    A[OTLP Receiver] --> B[Batch Processor]
    B --> C[Trace Exporter]
    B --> D[Metrics Exporter]
    B --> E[Log Exporter]
```

In actual configuration, each signal pipeline references compatible components.

## 15.3 Multiple pipelines

A Collector can have multiple pipelines.

Example:

```yaml
service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [batch]
      exporters: [otlp/trace_backend]

    metrics:
      receivers: [otlp]
      processors: [batch]
      exporters: [otlp/metrics_backend]

    logs:
      receivers: [otlp]
      processors: [batch]
      exporters: [otlp/log_backend]
```

The same receiver can be referenced by more than one pipeline.

## 15.4 Component naming

Collector components can have a type and an optional instance name.

For example:

```yaml
exporters:
  otlp/traces:
    endpoint: traces.example.com:4317

  otlp/metrics:
    endpoint: metrics.example.com:4317
```

The component type is `otlp`; `traces` and `metrics` identify separate instances.

## 15.5 Validate configuration

Before deployment, validate the configuration using the command supported by the installed Collector distribution.

For the standard Collector command:

```bash
otelcol validate --config=config.yaml
```

For the Contrib distribution:

```bash
otelcol-contrib validate --config=config.yaml
```

The executable name may differ depending on the package or container image.

Validation helps catch configuration errors, but it does not guarantee that every runtime endpoint is reachable or that the backend accepts the data.

## 15.6 Debug exporter

The debug exporter prints telemetry to the Collector's output.

It is useful for verifying:

- Whether the receiver accepts telemetry.
- Whether the pipeline is active.
- Whether attributes are present.
- Whether the processor modifies data as expected.

Use it for development and controlled debugging. Avoid dumping sensitive or high-volume telemetry into production logs.

---

# 16. Deployment patterns: agent and gateway

## 16.1 Agent pattern

An agent is a Collector deployed close to the application or workload.

It can run:

- As a sidecar.
- As a host-level service.
- As a DaemonSet in Kubernetes.

Architecture:

```mermaid
flowchart TD
    A[Application] --> B[Local Collector Agent]
    C[Host Metrics] --> B
    B --> D[Central Collector / Backend]
```

### Advantages

- Low network distance between application and Collector.
- Host- or workload-local collection.
- Can reduce direct application-to-backend coupling.
- Can offload some processing and buffering.

### Disadvantages

- More Collector instances to deploy and maintain.
- Resource consumption on application hosts.
- Host-level configuration and upgrades must be managed.
- A local agent does not automatically provide durable buffering.

## 16.2 Gateway pattern

A gateway is a centralized Collector service that receives telemetry from multiple applications or agents.

Architecture:

```mermaid
flowchart TD
    A[Service A] --> G[Gateway Collector]
    B[Service B] --> G
    C[Service C] --> G
    G --> D[Metrics Backend]
    G --> E[Trace Backend]
    G --> F[Log Backend]
```

### Advantages

- Centralized processing and routing.
- Easier management of backend credentials.
- Shared policies for filtering and enrichment.
- Independent scaling of telemetry processing.

### Disadvantages

- Additional network hop.
- Gateway capacity must be planned.
- Requires high availability and load balancing.
- Can become a bottleneck or single point of failure if deployed poorly.

## 16.3 Agent vs gateway

| Dimension | Agent | Gateway |
|---|---|---|
| Deployment | Close to workload | Centralized |
| Latency | Usually lower local hop | Adds network hop |
| Host data | Good access to local host | Depends on received data |
| Centralized control | Less centralized | Strong |
| Scaling | Often scales with hosts | Scale gateway fleet |
| Operations | Many instances | Fewer but more critical instances |

A hybrid model is common:

```
Applications
    |
Local Agent Collectors
    |
Load Balancer
    |
Gateway Collector Fleet
    |
Observability Backends
```

## 16.4 Scaling

Two broad strategies:

**Vertical scaling**

Increase resources allocated to a Collector instance.

Examples:

- More CPU.
- More memory.
- Higher network capacity.

**Horizontal scaling**

Distribute work across multiple Collector instances.

Examples:

- Multiple gateway replicas.
- Load balancing.
- Sharding or routing by trace ID where required.

For stateful or tail-sampling workloads, routing related spans to the same Collector instance is important. A generic load balancer may distribute spans from one trace to different instances, preventing correct trace-level decisions.

---

# 17. Reliability, performance, and data loss

## 17.1 Why telemetry can be lost

Telemetry is often generated faster than it can be exported.

Possible causes:

- Backend unavailable.
- Network interruption.
- Exporter timeout.
- Collector crash.
- Queue capacity exceeded.
- Memory pressure.
- Process restart.
- Incorrect pipeline configuration.

A successful application request does not guarantee that its telemetry was successfully delivered.

## 17.2 Batching

Batching groups telemetry before export.

Benefits:

- Fewer network requests.
- Lower per-request overhead.
- Better export throughput.

Trade-off:

- Data may wait until a batch is ready or a timeout expires.
- Larger batches can increase memory usage.

## 17.3 Queues and retries

Exporters may use sending queues and retry behaviour.

Conceptual flow:

```
Receiver
   |
Processor
   |
Exporter Queue
   |
Send attempt
   |
   +---- Success ----> Remove from queue
   |
   +---- Failure ----> Retry / backoff
                         |
                         +--> Queue fills --> Drop / backpressure
```

The exact behaviour depends on exporter configuration and Collector implementation.

## 17.4 In-memory vs persistent queues

**In-memory queue**

- Fast.
- Simple.
- Lost when the Collector process terminates unexpectedly.

**Persistent queue**

- Can survive some process restarts when backed by persistent storage.
- Requires disk capacity and storage lifecycle management.
- Does not guarantee delivery in every failure scenario.

Persistent storage must be configured and tested. Merely enabling a queue does not make it durable.

## 17.5 Memory limiter

The memory limiter processor helps protect the Collector from excessive memory use.

It can refuse or drop incoming data under memory pressure, depending on the configuration and pipeline behaviour.

Use it with sensible batching, queue sizing, and resource limits.

## 17.6 Backpressure

Backpressure occurs when downstream components cannot accept data at the rate it is produced.

For example:

- Applications generate 20,000 spans per second.
- The Collector can export only 10,000 spans per second.
- The queue grows.
- Memory or disk capacity becomes exhausted.

Possible mitigations:

- Increase Collector capacity.
- Reduce unnecessary telemetry.
- Use batching.
- Tune queue sizes.
- Scale out.
- Improve backend throughput.
- Apply sampling or filtering thoughtfully.

## 17.7 Sampling

Sampling reduces the volume of trace data retained or exported.

Common approaches:

- Head sampling: decision is made near the start of a trace.
- Tail sampling: decision is made after observing trace data, usually in a Collector pipeline.

Head sampling is efficient but may not know whether a request will later fail.

Tail sampling can retain important traces based on their final characteristics, but it requires buffering and trace-aware routing.

---

# 18. Debugging and maintenance

## 18.1 Debugging checklist

When telemetry is missing, investigate in order:

1. Is the application instrumented?
2. Is the SDK initialized?
3. Is the service name and resource configured?
4. Is the exporter enabled?
5. Is the endpoint correct?
6. Is the correct protocol being used?
7. Is the Collector receiver listening?
8. Does the pipeline reference the receiver?
9. Are processors dropping or modifying data?
10. Is the exporter reachable?
11. Is the backend accepting the telemetry?
12. Are sampling or filtering rules excluding the data?

## 18.2 OTLP endpoint and protocol mismatch

OTLP commonly supports:

| Protocol | Default port | Typical use |
|---|---:|---|
| OTLP/gRPC | 4317 | gRPC transport |
| OTLP/HTTP | 4318 | HTTP transport |

A common problem is configuring an HTTP exporter against a gRPC endpoint or vice versa.

For example:

```text
HTTP exporter -> http://collector:4318
gRPC exporter -> collector:4317
```

Verify the actual receiver configuration. Ports are conventions, not proof that a receiver is listening.

## 18.3 Context propagation debugging

If traces are fragmented:

- Inspect the outgoing request's traceparent header.
- Inspect the incoming request at the next service.
- Check propagator configuration.
- Check proxy and gateway header forwarding.
- Check asynchronous execution context.
- Verify that the downstream span is a child or linked span as intended.

## 18.4 Collector debugging

Useful approaches:

- Validate the YAML configuration.
- Enable the debug exporter temporarily.
- Inspect Collector logs.
- Check receiver and exporter metrics.
- Inspect health-check endpoints when configured.
- Confirm that the relevant pipeline is enabled.
- Check queue and memory usage.
- Check backend connectivity and authentication.

## 18.5 zPages

The zPages extension can expose internal diagnostic information about the Collector, depending on the distribution and configuration.

It can help inspect pipeline activity and troubleshooting information.

Treat diagnostic endpoints as operational interfaces: restrict access and do not expose them publicly without appropriate protection.

## 18.6 Configuration and version management

Collector component availability depends on the distribution:

- Core distribution.
- Contrib distribution.
- Vendor-specific distributions.

A configuration that works in one distribution may fail in another because a receiver, processor, exporter, or extension is missing.

Pin versions, test upgrades, and check component documentation for the exact release.

---

# 19. End-to-end Java example

This section connects the concepts into one small application-level example.

## 19.1 Dependency concept

A Java application generally needs the relevant OpenTelemetry API and SDK components, plus exporters and instrumentation integrations.

The exact dependency versions should be aligned using a compatible OpenTelemetry release and, where appropriate, the OpenTelemetry BOM.

Do not copy an old dependency version blindly into a new project.

Official Java documentation: https://opentelemetry.io/docs/languages/java/

## 19.2 Initialize the SDK

The following is a simplified example using an OTLP HTTP trace exporter.

```java
import io.opentelemetry.api.OpenTelemetry;
import io.opentelemetry.api.trace.Span;
import io.opentelemetry.api.trace.SpanKind;
import io.opentelemetry.api.trace.StatusCode;
import io.opentelemetry.api.trace.Tracer;
import io.opentelemetry.context.Scope;
import io.opentelemetry.exporter.otlp.trace.OtlpGrpcSpanExporter;
import io.opentelemetry.sdk.OpenTelemetrySdk;
import io.opentelemetry.sdk.resources.Resource;
import io.opentelemetry.sdk.trace.SdkTracerProvider;
import io.opentelemetry.sdk.trace.export.BatchSpanProcessor;

import static io.opentelemetry.api.common.AttributeKey.stringKey;

public class TelemetryExample {

    public static void main(String[] args) {
        Resource resource = Resource.getDefault().toBuilder()
            .put("service.name", "order-service")
            .put("service.version", "1.0.0")
            .build();

        OtlpGrpcSpanExporter exporter =
            OtlpGrpcSpanExporter.builder()
                .setEndpoint("http://localhost:4317")
                .build();

        SdkTracerProvider tracerProvider =
            SdkTracerProvider.builder()
                .setResource(resource)
                .addSpanProcessor(
                    BatchSpanProcessor.builder(exporter).build()
                )
                .build();

        OpenTelemetry openTelemetry =
            OpenTelemetrySdk.builder()
                .setTracerProvider(tracerProvider)
                .build();

        Tracer tracer =
            openTelemetry.getTracer("com.example.orders", "1.0.0");

        Span span = tracer.spanBuilder("order.create")
            .setSpanKind(SpanKind.INTERNAL)
            .startSpan();

        try (Scope scope = span.makeCurrent()) {
            span.setAttribute(stringKey("order.id"), "ORD-1042");

            createOrder();

            span.setStatus(StatusCode.OK);
        } catch (Exception exception) {
            span.recordException(exception);
            span.setStatus(StatusCode.ERROR);
            throw exception;
        } finally {
            span.end();
            tracerProvider.close();
        }
    }

    private static void createOrder() {
        System.out.println("Creating order...");
    }
}
```

This example demonstrates resource configuration, SDK initialization, tracer creation, span creation, attributes, exception recording, and export.

For a long-running server, do not close the provider after each request. Initialize it once during application startup and shut it down during application termination.

## 19.3 Example Collector endpoint

A matching local OTLP/gRPC receiver can listen on port 4317:

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317

processors:
  batch:

exporters:
  debug:
    verbosity: basic

service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [batch]
      exporters: [debug]
```

Run the Collector using a distribution that contains the configured components.

## 19.4 What happens when the example runs?

```mermaid
sequenceDiagram
    participant App as Java Application
    participant SDK as OTel SDK
    participant Collector
    participant Backend
    App->>SDK: Create order.create span
    App->>SDK: Record order.id
    App->>SDK: End span
    SDK->>Collector: Export OTLP trace
    Collector->>Collector: Receive and batch
    Collector->>Backend: Export telemetry
```

If using the debug exporter, the Collector prints the received span instead of sending it to a remote backend.

---

# 20. Production checklist

## Application instrumentation

- [ ] Service name is stable and meaningful.
- [ ] Service version and environment are configured.
- [ ] Automatic instrumentation coverage is understood.
- [ ] Important business operations have manual spans where needed.
- [ ] Errors are recorded consistently.
- [ ] Sensitive information is excluded.
- [ ] Metric attributes have bounded cardinality.
- [ ] Context propagation works across service boundaries.

## SDK and exporter

- [ ] SDK is initialized once per application lifecycle.
- [ ] Export protocol matches the receiver.
- [ ] Export timeouts are configured appropriately.
- [ ] Batch processing is enabled where suitable.
- [ ] Shutdown flushes telemetry where supported.
- [ ] Sampling is understood and tested.

## Collector

- [ ] Configuration validates.
- [ ] Required components exist in the selected distribution.
- [ ] Memory limiter and batch processors are considered.
- [ ] Queue and retry behaviour are understood.
- [ ] Persistent storage is configured if required.
- [ ] Health checks and diagnostics are secured.
- [ ] Collector resource usage is monitored.
- [ ] Gateway replicas and routing are planned.
- [ ] Backend credentials are protected.

## Operations

- [ ] Telemetry delivery is tested during backend outages.
- [ ] Collector restarts and upgrades are tested.
- [ ] Data retention and cost are reviewed.
- [ ] Dashboards and alerts use consistent semantic conventions.
- [ ] Trace-to-log correlation is verified.
- [ ] Sampling and filtering do not hide critical incidents.

---

# 21. Quick revision sheet

## Core concepts

| Term | Remember |
|---|---|
| Observability | Infer internal system behaviour from outputs |
| Monitoring | Detect known conditions and alert |
| Telemetry | Measurements and events emitted by systems |
| Instrumentation | Adding measurement capabilities |
| OpenTelemetry | Vendor-neutral telemetry framework |
| OTLP | OpenTelemetry Protocol |
| Collector | Receives, processes, and exports telemetry |
| Resource | Identifies the telemetry-producing entity |
| Instrumentation scope | Identifies the instrumentation source |

## Signals

| Signal | Main purpose |
|---|---|
| Metrics | Numerical measurements over time |
| Logs | Records of events |
| Traces | Request execution across operations |
| Profiles | Resource usage and code execution behaviour |

## Metric instruments

| Instrument | Behaviour | Example |
|---|---|---|
| Counter | Only increases | Total requests |
| UpDownCounter | Increases or decreases | Active requests |
| Gauge | Current observation | Queue depth |
| Histogram | Distribution of values | Request duration |

## Tracing

| Term | Meaning |
|---|---|
| Trace | Connected execution of a request |
| Span | One operation in a trace |
| Span event | Timestamped event inside a span |
| Span link | Relationship between spans without parent-child semantics |
| Trace ID | Identifies the trace |
| Span ID | Identifies a span |
| Propagator | Injects and extracts context |
| Baggage | Propagated key-value context |

## Collector

| Component | Responsibility |
|---|---|
| Receiver | Accepts telemetry |
| Processor | Modifies or processes telemetry |
| Exporter | Sends telemetry to a destination |
| Extension | Adds supporting Collector functionality |
| Connector | Links Collector pipelines |
| Pipeline | Defines signal flow |

## Deployment

| Pattern | Main idea |
|---|---|
| Agent | Collector close to workload |
| Gateway | Centralized Collector service |
| Vertical scaling | Add resources to an instance |
| Horizontal scaling | Add more instances |

## Reliability

| Metric | Meaning |
|---|---|
| MTTD | Mean Time to Detect |
| MTTR | Mean Time to Repair / Restore |
| MTBF | Mean Time Between Failures |
| MTTF | Mean Time to Failure |

## Debugging order

```text
Instrumentation
    -> SDK initialization
    -> Exporter configuration
    -> Protocol and endpoint
    -> Collector receiver
    -> Pipeline
    -> Processor
    -> Exporter
    -> Backend
```

---

## Official references

Use these as the source of truth when checking version-specific behaviour:

- [OpenTelemetry documentation](https://opentelemetry.io/docs/)
- [OpenTelemetry specification](https://opentelemetry.io/docs/specs/otel/)
- [OpenTelemetry concepts](https://opentelemetry.io/docs/concepts/)
- [OpenTelemetry Java](https://opentelemetry.io/docs/languages/java/)
- [OpenTelemetry Collector](https://opentelemetry.io/docs/collector/)
- [Collector configuration](https://opentelemetry.io/docs/collector/configuration/)
- [OTLP specification](https://opentelemetry.io/docs/specs/otlp/)
- [Semantic conventions](https://opentelemetry.io/docs/specs/semconv/)
- [W3C Trace Context](https://www.w3.org/TR/trace-context/)
- [W3C Baggage](https://www.w3.org/TR/baggage/)

> **Version note:** OpenTelemetry evolves continuously. Component names, semantic conventions, configuration fields, and signal maturity can change. Treat the official specification and documentation for the exact version deployed as authoritative.
