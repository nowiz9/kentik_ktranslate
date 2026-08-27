# Chapter 1: Introduction to `ktranslate`

Welcome to the absolute beginner's guide to `ktranslate`, Kentik's open-source Swiss Army knife for network observability data. Whether you're entirely new to Network Management Systems (NMS) or just new to Kentik's approach, this guide will walk you through what `ktranslate` is, how it works, and why it's built the way it is.

---

## What is `ktranslate`?

At its core, `ktranslate` is a **data router and translator** for network observability.

If we use an analogy, imagine you run a massive international airport. Passengers (network data) are constantly arriving from dozens of different countries, all speaking different languages (different network protocols like SNMP, NetFlow, Syslog, VPC Flow Logs).

To make sense of everything, you need a team of interpreters. `ktranslate` is your automated, high-speed interpretation service.
* It **listens** for incoming data in various formats.
* It **translates** that data into a common, easy-to-understand format (usually JSON).
* It **routes** (or "sinks") that translated data to its final destination, whether that's Kentik's own SaaS platform, a cloud storage bucket like AWS S3, an event stream like Kafka, or other observability platforms like New Relic or Datadog.

### Why is it being used?
Historically, NMS platforms required you to install proprietary agents or hardware appliances to collect network data. This led to vendor lock-in and made it difficult to share data across different teams (e.g., NetOps wanting SNMP, DevOps wanting Prometheus metrics).

`ktranslate` is used because it democratizes network data. By running as a lightweight, open-source Go binary or Docker container, it allows you to ingest telemetry from *anywhere* and send it *everywhere*, without being locked into a single vendor's ecosystem.

### Context: Predecessors and Successors

**In the General NMS World:**
*   **Predecessors:** Traditional NMS tools (like older versions of SolarWinds or PRTG) heavily relied on monolithic, proprietary collectors. You sent data *to* the tool, and the data stayed *in* the tool.
*   **Successors/Modern Equivalents:** Modern observability pipelines (like OpenTelemetry Collector or Vector) share `ktranslate`'s philosophy of decoupling ingestion from storage. `ktranslate` is essentially an observability pipeline highly specialized for network data.

**Within Kentik:**
*   **Predecessor:** Before `ktranslate`, Kentik customers often used `chfagent` (Kentik's older agent) or sent raw flows directly to Kentik ingest IPs. While direct ingest still exists, it lacked the flexibility to route data to non-Kentik destinations locally.
*   **Successor:** `ktranslate` *is* the current generation. However, it continues to evolve. For example, it recently added support for OpenTelemetry (`-format=otel`) (see [`pkg/formats/otel`](../../../pkg/formats/otel)), aligning itself with the industry-standard successor for general telemetry collection.

---

**Next:** [Chapter 2: Architecture and Internals](../02-architecture/README.md)
