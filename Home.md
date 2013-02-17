##  Introduction to Distributed Network Protocol 3.0 (DNP3)

DNP3 (IEEE-1815, latest revision 2012) is a telemetry (aka SCADA) protocol. As such, it is primarily concerned with the reliable and efficient delivery of measurement data from an **_outstation_** (aka slave) in the field to a utility **_master_**. Control requests, the canonical example being the operation of circuit breaker, are occasionally made from the master to outstation by an operator or an automated process. DNP3 can do other related tasks such as time synchronization, file transfer, etc. A full copy of the IEEE standard document would be useful, but not strictly required to use this library. It is recommended that you at least scan a copy to familiarize yourself with the basic concepts.

### What are the advantages of DNP3 over simple protocols like Modbus?

There are a number of ways that DNP3 differs from Modbus:
* Measurement data in dnp3 occurs in **_events_**. This means that an outstation is aware of which measurements a master has received and is able to only report the changes. This drastically reduces the amount of network traffic, especially for larger outstations.
* An **_unsolicited_** mode allows an outstation to "push" measurement data to a master as changes occur. Not only does this reduce network chatter, but it also reduces latency. A master doesn't have to **_scan_** an outstation at a high rate to maintain a high refresh rate for an operator console.
* DNP3 has a very strong Cyclic Redundancy Check (CRC) built into its lowest layer. This offers much better error error resilience over lossy transport media than a check-sum.
* DNP3 is very scalable compared to Modbus. What is meant by this is that outstation databases can be of arbitrary size. In modbus, responses are limited to a certain size, whereas a dnp3 outstation can response with a virtually unlimited number of message **_fragments_** that are individually parse-able.