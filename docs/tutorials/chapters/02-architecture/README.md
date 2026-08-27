# Chapter 2: Architecture and Internals

`ktranslate` is built around a highly modular pipeline architecture. The code is organized into three main pillars, which you can see in the `pkg/` directory of the source code:

1.  **Inputs** ([`pkg/inputs/`](../../../pkg/inputs/)): Where data comes from.
2.  **Formats** ([`pkg/formats/`](../../../pkg/formats/)): How data is structured in transit.
3.  **Sinks** ([`pkg/sinks/`](../../../pkg/sinks/)): Where data goes.

### Visualizing the Pipeline

```mermaid
graph TD
    subgraph Inputs ["Inputs (pkg/inputs/)"]
        SNMP[SNMP Poll/Traps]
        Flow[NetFlow/IPFIX/sFlow]
        VPC[VPC Flow Logs]
        Syslog[Syslog]
    end

    subgraph Core ["Core Engine (ktranslate)"]
        Parser[Protocol Decoders]
        JCHF[(JCHF - Common Internal Format)]
        Rollup[Rollups & Filtering]
    end

    subgraph Formats ["Formats (pkg/formats/)"]
        FJSON[JSON / Flat JSON]
        FNetFlow[NetFlow]
        FProm[Prometheus]
        FOtel[OpenTelemetry]
    end

    subgraph Sinks ["Sinks (pkg/sinks/)"]
        SKentik[Kentik SaaS]
        SNewRelic[New Relic]
        SKafka[Kafka]
        S3[AWS S3 / GCS]
    end

    SNMP --> Parser
    Flow --> Parser
    VPC --> Parser
    Syslog --> Parser

    Parser -->|Translates to| JCHF
    JCHF --> Rollup

    Rollup --> FJSON
    Rollup --> FNetFlow
    Rollup --> FProm
    Rollup --> FOtel

    FJSON --> SKentik
    FJSON --> SKafka
    FJSON --> SNewRelic
    FProm --> S3
    FOtel --> SNewRelic

    classDef input fill:#d4edda,stroke:#28a745,stroke-width:2px;
    classDef core fill:#cce5ff,stroke:#007bff,stroke-width:2px;
    classDef format fill:#fff3cd,stroke:#ffc107,stroke-width:2px;
    classDef sink fill:#f8d7da,stroke:#dc3545,stroke-width:2px;

    class SNMP,Flow,VPC,Syslog input;
    class Parser,JCHF,Rollup core;
    class FJSON,FNetFlow,FProm,FOtel format;
    class SKentik,SNewRelic,SKafka,S3 sink;
```

### The Internal "Lingua Franca": JCHF
If `ktranslate` is an interpreter, it needs an internal language to translate everything *into* before translating it *out* to the final destination.

In `ktranslate`, this internal format is called **JCHF** (JSON Custom Hash Format), defined in [`pkg/kt/types.go`](../../../pkg/kt/types.go). When a NetFlow packet or an SNMP response arrives, it is immediately parsed and mapped into a `JCHF` struct. This means the output modules (Formats/Sinks) don't need to know how to parse NetFlow—they only need to know how to read the `JCHF` struct.

### Examples in Action

**Example 1: SNMP Polling to Kafka**
1.  **Input:** You configure `ktranslate` to poll a router via SNMP (using [`pkg/inputs/snmp`](../../../pkg/inputs/snmp)).
2.  **Core:** The SNMP data (interface metrics, CPU usage) is converted into a `JCHF` object.
3.  **Format:** You set `-format=json`. The `JCHF` object is serialized into JSON ([`pkg/formats/json`](../../../pkg/formats/json)).
4.  **Sink:** You set `-sinks=kafka`. The JSON is written to your Kafka topic ([`pkg/sinks/kafka`](../../../pkg/sinks/kafka)).

**Example 2: NetFlow to OpenTelemetry**
1.  **Input:** A switch sends NetFlow v9 to `ktranslate` ([`pkg/inputs/flow`](../../../pkg/inputs/flow)).
2.  **Core:** The flow data is decoded (using the `netsampler/goflow2` library under the hood) and mapped to `JCHF`.
3.  **Format:** You set `-format=otel` ([`pkg/formats/otel`](../../../pkg/formats/otel)).
4.  **Sink:** You route it to an OpenTelemetry collector or compatible backend.

---

**Next:** [Chapter 3: Engineering Choices](../03-engineering-choices/README.md)
**Previous:** [Chapter 1: Introduction](../01-introduction/README.md)
