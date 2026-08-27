# Chapter 3: Engineering Choices: Pros and Cons

Building a high-throughput network data pipeline requires specific engineering choices. Here are the pros and cons of how `ktranslate` was built.

### Choice 1: Written in Go (Golang)
`ktranslate` is written entirely in Go.

*   **PROS:**
    *   **High Concurrency:** Go's goroutines make it exceptionally good at handling thousands of simultaneous incoming connections (e.g., massive bursts of NetFlow packets).
    *   **Single Binary:** Go compiles down to a single statically linked binary. You don't need to install Python, Java, or Node.js on your server to run it. Just download the executable and run it.
    *   **Performance:** Go is a compiled language, offering performance close to C++, which is critical when processing gigabytes of network traffic per second.
*   **CONS:**
    *   **Memory Management:** While Go has garbage collection, highly intensive packet processing can sometimes cause memory spikes during garbage collection cycles compared to manually memory-managed languages like Rust or C.

### Choice 2: The JCHF Abstraction Layer
Every piece of data is converted to the `JCHF` struct ([`pkg/kt/types.go`](../../../pkg/kt/types.go)) before output.

*   **PROS:**
    *   **Extensibility:** If you want to add a new destination (e.g., Splunk), you just write a Sink module that reads `JCHF`. You don't have to rewrite the NetFlow or SNMP parsers.
    *   **Consistency:** The output format is standardized regardless of where the data originated.
*   **CONS:**
    *   **Overhead:** Creating and destroying millions of `JCHF` structs per second creates CPU and memory allocation overhead. A purely zero-copy routing mechanism might be faster but would be infinitely harder to maintain.

### Choice 3: Pluggable Format & Sink Interfaces
If you look at [`pkg/sinks/sinks.go`](../../../pkg/sinks/sinks.go), you'll see a `SinkImpl` interface. Every sink (Kafka, S3, etc.) must implement this interface.

*   **PROS:**
    *   **Clean Codebase:** Developers can work on the AWS S3 sink without ever touching or understanding the Kafka sink.
    *   **Community Contributions:** It is very easy for open-source contributors to add support for their preferred database or messaging queue.
*   **CONS:**
    *   **Configuration Complexity:** Because it supports so many inputs and outputs, the command-line flags and configuration files can be overwhelming for a beginner (as seen in the massive list of flags in [`cmd/ktranslate/main.go`](../../../cmd/ktranslate/main.go)).

---

## Conclusion

`ktranslate` is a powerful, flexible tool designed to free your network data. By understanding its modular Input -> Core -> Format -> Sink architecture, you can adapt it to almost any network observability use case.

**Previous:** [Chapter 2: Architecture](../02-architecture/README.md)
