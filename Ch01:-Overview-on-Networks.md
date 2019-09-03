### Network Essentials: 
* **Layer1: Local Area Networks (LAN) Layer** or **Link Layer** or **MAC Layer** - “physical” networks that provide the connection between machines.
  * Physical Layer (Layer 1.0) - electrical/optical/radio connections.
  * Logical Layer (Layer 1.1) - Layer 1 of network stack.
* **Layer2: IP Layer** or **Internet Protocol Layer** - provides an abstraction for connecting multiple LANs into the Internet.
* **Layer3: TCP Layer** or **Transport Layer** - deals with transport and connections and actually sending user data.
* **Layer4: Application Layer** - used by Software.

Note: ad hoc classification breaks the Layer 1 into Layer 1 and Layer2 as:
  * **Layer1: Physical Layer**
  * **Layer2: Logical Layer**
  * **Layer3: IP Layer** or **Internet Protocol Layer**.
  * **Layer4: TCP Layer** or **Transport Layer**
  * **Layer5: Application Layer**

### Other topics:
* **datagram forwarding** - central to packet-based switching and routing, is

### Data Rate, Throughput and Bandwidth:
* **Data Rate**: the rate at which bits are transmitted
* **Throughput**:  refers to the overall effective transmission rate, taking into account things like transmission overhead, protocol inefficiencies and perhaps even competing traffic (measured at a higher network layer than the data rate).

Note:
* **bandwidth** - refers to either **Data Rate** or **Throughput**, but mostly used as a synonym for data rate.

Units:
* **kb (kilo bit)**: 1,000 bits
* **kB (kilo byte)**: 8 * 1,000 = 8,000 bits or 1,000 Bytes.
* **Kib (kibi bit)**: 1,024 bits
* **KiB (kibi byte)**: 8 * 1,024 = 8,096 bits or 1,024 Bytes.

### Packets:
* **Packets**: modest-sized, 8-bit wide, buffers of data, transmitted as a unit through some shared set of links.
* **Packet Header**: contains delivery information 
  * in **Datagram Forwarding** header contains Destination Address.
  * in **Circuit-Switching** header contains connection identifier.
* Packets are often referred to as:
  * **frames** at the **LAN layer (MAC)**
  * **segments** at the **Transport layer (TCP)**.
* Each layer adds its own header. 
  * Ethernet Headers (Link Layer) - typically 14 bytes,
  * IP headers (Internet Protocol Layer) - 20 bytes.
  * TCP headers (Transport Layer) - 20 bytes.

Note: RFC 1700 specifies that Internet protocols use big-endian byte order (a.k.a. network byte order).

### DATAGRAM FORWARDING: A Packet Delivery Method:
* In this method, packet headers contain a destination address. Based on the destination address, the intervening switches or routers forward the packet to the correct destination.

