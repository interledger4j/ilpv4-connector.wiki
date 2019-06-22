# ILPv4 Connector Performance Benchmark Overview
This page outlines a benchmarking suite for ILPv4 Connector implementations. This benchmark seeks to quantify various performance metrics including latency and throughput. 

The benchmark standardizes sender/receiver nodes, inbound/outbound Link types, and various other attributes in order to arrive at a collection of standardized test measurements that can be used to compare the performance of various ILPv4 Connector implementations.

# Test Types
The following test types are defined by this benchmarking suite. While these tests could be run using different inbound/outbound links, the benchmark specifies that the same inbound/outbound Link types are used in each test in order to minimize the number possible benchmark permutations, while also isolating sources of data. For example, the PPS test (see below) MUST be run using two ILP-over-HTTP links, and then separately using two BTP links.

## Pings/second (PPS)
This metric measures how many [Unidirectional Ping](https://ping.example.com) packets the Connector can process through its normal subsystems. 

Packets enter the connector through a source link (a simple Sender), are routed to a Ping handler, and then fulfilled. By removing any outbound link processing, this test provides a good measure of the performance of the inbound half of a Connector's implementation.

## Routed Packets per-Second (RPS)
This metric measures performance of a Connector's "happy path" subsystems, which include inbound links, router, and outbound links. 

Packets enter the connector through a source link (a simple Sender), are routed to a `test.` address that exists in the Connector's routing table, and then forwarded via an Outbound Link a simple Receiver that immediately fulfills the packet. 

### Future Test Types
This section contains potential future test types.

#### Child-Routed Packets per-Second (CRPS)
This measures how many packets the Connector can process through its routing subsystem when the destination is a child address of the Connector itself.

## Test Metrics
For each of the types defined above, the benchmark MUST measure total throughput (in packets-per-second) as well as average latency-per packet.

* Latency: TBD

* Throughput: TBD 

# Source Code