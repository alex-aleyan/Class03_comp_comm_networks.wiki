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
* In Datagram Forwarding: each packet is forwarded “in isolation”; the switches involved do not have any awareness of any higher-layer logical connections established between endpoints.
* Each Switch/Router contains a **forwarding table** of ```destination address, next_hop``` pairs.
* When packet arrives to the switch, the switch looks up the destination address in the ** forwarding table** to determine **next_hop** (immediate-neighbor's address or switch's port).
* **destination entries** in the **forwarding table** don't have to match the **destination address** of the arrived packet. It can forward the packet based on the IP Prefix towards the correct subnet/LAN.
* Datagram forwarding is used both by Ethernet switches and by IP routers. Switching vs Routing. :
  * **Switching Devices**: acting at the **LAN layer** and forwarding packets based on the **LAN address**. **Destinations** in Ethernet forwarding tables are **individual nodes**
  * **Routers**: acting at the **IP layer** and forwarding on the **IP address**. The **destinations** in **IP routers** are **entire networks** (that is, sets of nodes). ??? So they forward based on the IP Prefix (subnet)?

### Traffic Engineering 
* **traffic engineering**: any intentional selection of one route over another, or any elevation of the
priority of one class of traffic.
* **Distance-Vector Routing-Update Algorithms**: build forwarding tables on their own, but those tables are greatly influenced by the administrative assignment of link costs.
* **Pure Datagram Forwarding**: used at either the LAN or the IP layer, the path taken by a packet is determined solely by its destination, and traffic engineering is limited to the choices made between alternative paths.
* Traffic Routine can be influenced by:
  * taking Quality-of-Service information into account.
  * having the network manager assigning traffic a higher priority queues.
* Traffic Engineering Limitations:
  * At LAN Layer: limited to software defined networking (see Ch2.8 Software defined Networking).
  * At IP Layer: more strategies are available (see Ch20 QoS).

### Routing Loops:
* Routing Loop: 
  * result from a set of entries in the forwarding tables that cause some packets to circulate endlessly.
  * occur due to the distributed nature of the forwarding tables creation process - no global authority to detect inconsistencies.
  * prevented by disallowing loops in the network topology.
* linear routing loop - occurs in networks where the underlying link topology is loop-free and a packet is forwarded back and forth via the same physical link.
  * linear routing loops are prevented by not having the switches forward a packet back out the interface by which it arrived.
* **Ethernet (Link Layer???)** 
  * avoids **nonlinear routing loops** by disallowing loops in the underlying network topology.
  * avoids **linear routing loops** by not having switches forward a packet back out the interface by which it arrived.
* **IP Layer** - provided an 8-bit Time To Live (TTL) field in the IP Header. Set by sender and decremented by 1 at each hop. Packet is discarded when TTL = 0.

### Congestion (bottle neck issue; most packet losses are due to congestion)
* **Congestion**: packets arriving faster than they can be sent out.
* Monitoring links and routers for congestion is used to determine the parts of the network that could use an upgrade.
* Congestion does not mean that a network has a shortage of bandwidth but simply the network’s feedback that the maximum transmission rate has been reached. However, congestion is a sign of a problem in real-time networks and can be addressed by limiting the acceptance of new connections until sufficient resources are available.
* **Congestion** is considered to happen when
  * the queue is just beginning to build up (known as **knee/contention**; the slope of the load vs throughput graph flattens)
  * the point where the queue is full and packets are lost (cliff: packet losses may lead to a precipitous decline in throughput).
* Typical Causes:
  * happen when the inbound interface has a higher bandwidth than the outbound interface.
  * traffic arriving on multiple inputs and all destined for the same output.
* Typical Solution:
  * queuing packets if packets are arriving faster than they can be sent.
  * drop the packets that arrive after the queue is full.

### Packets (continued):
* Packets are the key to supporting shared transmission lines.
* Packets allow the multiplexing of multiple communications channels over a single cable and avoids using a dedicated physical line between every pair of machines. **Virtual Circuits** (Ch3.4) between every pair of machines in a data center are common; see 3.4 Virtual Circuits).
* Packets have a maximum packet size:
  * maximum packet size determines the max time (the time it takes to send a signle max sized packet) a sender can take over a transmission line before other senders get a chance.
  * drawback to large packets is that, if the packet is corrupted, the entire packet must be re-transmitted.
* Total Packet delay from Source to Sink: Total Delay = Bandwidth D + Propagation D + Store-n-Forward D + Queuing D
  * Bandwidth Delay = Bytes to Send / Bandwidth; a per link delay; example: sending 1000 Bytes at 20 Bytes/millisecond will take 50 ms
  * Propagation Delay due to the speed of light. The time it takes the electrical signal to propagate thru the cable.
  * Queuing Delay: waiting in line at busy routers. 
    * can exceed 1 sec but generally less that 10ms and often less than 1ms.
    * the only delay reducible thru careful engineering.

### LANs and Ethernet.
* Local-area Network consists of:
  * **physical links** (serial lines)
  * **hardware** connecting hosts to the links
  * **protocols** to make everything work together.
* Ethernet is the most common type of LAN.
* Unsiwtched Ethernet: 
  * allows more than 2 stations to tap into a single line.
  * data collision can occur thus reducing the throughput. Mediation is often implemented to detect collisions.
  * password sniffing poses a security threat since everyone on the line received the message transmitted by the sender (nodes communication on a single line is essentially a broadcast).
* Almost all Ethernet is fully switched nowadays.
  * Switching eliminates most ethernet collisions, but introduced queuing issues
  * **Ethernet Switch Queues** rarely fill up.!
  * **IP Router Queues** do get filled up!
  * Switching prevents host-based eavesdropping; encryption further resolves this issue.
* **MAC Address (Physical Address, Hardware Address, Ethernet Address)** is assigned during manufacturing and is unique.
* **IP Address** is assigned administratively by local site.
* If arriving packet's MAC Address matches the MAC of the network interface (port, NIC) it arrived onto, the packet is forwarded to the attached CPU via an Interrupt.
* Broadcast Address:
  * Ethernet has a designated boardcast address.
  * if a switch received a broadcast address, it forwards the packet on every port except the one it received it on.
  * Typical broadcast queries:
    * "Will the designated server please answer"
    * "will the host with the given IP address please tell me you MAC" (by **ARP Protocol**; used for **forwarding tables**)
* **Unicast** traffic addressed to a single, particular host
* **Forwarding table**
  * used to store <host,interface> pair or <host, next_hop> pair.

### IP Internet Protocol
* allows scaling to enormous size without producing unmanageably large forwarding tables.
* **IP Networks** used to be viewed as internetworks of basic** LAN**s; nowadays Internet is viewed as a one large network.
* **IP** provides
  * **Addressing and Routing** mechanism.
  * **Fragmentation** (a.k.a. **Segmentation**): division of large packets into multiple smaller ones; packets up to **576 bytes** required to be supported.
* **IP Headers**:
  * contain an **IP Address** and **IP Type**.
  * **Ethernet Header** stays with a packet for **one hop** only
  * **IP Header** stays with a packet for its entire journey across the Internet.
* **IP Address** consists of **Network Part** (locator; aka network number, network address, network prefix) and **Host Part** (identifier).
  * The **network/host division** point (**network mask**) is not carried within the **IP Header**; routers negotiate this division point when they negotiate the **next_hop** forwarding information.
  * **Hosts** on the same **physical LAN** share the same **network prefix** and thus are part of the same **IP network**.
* **IP** is best effort (connectionless) system - acknowledgment/retransmission are not implemented at the **IP Layer**.
* TCP Layer residing on top of the IP Layer provides a connection-oriented network. 
  * *virtual-circuit switching** can be used to implement a connection-oriented network (alternative to datagram switching).
* Connectionless networking Benefits:
  * more reliable conceptually : routers do not retain a connection state and therefore cannot lose connection state.
  * path taken by packets in higher-level connetion can be dynamically rerouted.
  * makes it harder for providers to bill by the connetion.
* Connection-oriented networking Benefits:
  * routers are better positioned to accept **reservations** and to make **quality-of-service** guarantees (currently difficult with Voice-over-IP aka VoIP,).
  * The most common IP packet loss is **router queue overflows** due to network **congestion** (Packet
losses due to packet corruption are rare). In **Connectionless network hosts can overwhelm a router causing **queue overflow**.

### IP Forwarding (Layer 3):
* IP routers use datagram forwarding using forwarding tables.
* The **forwarding tables** used by IP Layer specify destination as **network prefixes** 
  * the goal of IP Forwarding is to deliver packets to the correct LAN (not host), and a separate process delivers the packets to the correct host.
  * building **<network prefixes,port>** pair forwarding tables (as opposed a list of exact addresses reachable per each port) is the key to IP Scalability'
    * reduces the size of the forwarding-table entries.
    * yields faster look-up time.
    * saves processing bandwidth and overhead a router would require too process individual addresses.
* terminology
  * **Forwarding** - packet forwarding process.
  * **Routing** - the mechanisms by which the forwarding tables are maintained and updated.
* How IP Forwarding works:
  * First, source host determines if destination host is on the same LAN but comparing source host's network prefix to the destination host's network prefix.
    * if the network prefixes match
      * the two hosts are on the same LAN.
      * source host therefore will use **direct LAN delivery** by looking up the physical address (MAC) for destination host (most likely using ARP Protocol).
      * all done!
    * if the network prefixes don't match
      * Source host looks up the router to use.
      * the source host uses the MAC of the router to send the packet (the routers along the route continuously replace the MAC but not the IP address of the destination host in the packet).
      * when a router receives the packet, 
        * it strips off the LAN Header (Data Link Layer), but leaves the IP Header.
        * using the network prefix of the destination ip address, the router determines if any of its interfaces are on the same LAN address.
          * if yes, then router uses direct LAN delivery to the destination host.
          * if no, then the router looks up the **forwarding table** to look up the port for next hop and uses direct LAN delviery to the next router using next router's MAC address in the LAN Header (Data Link Layer) while changing the IP Header unchaged,
      * The above step is repeated from router to router until the packet reaches the destination.
* **HIerarchical Routing** - protocols that support different net/host division points at different places in the network.
* **Internet Backbone** - IP Routers specialized in large scale routing on the commercial internet and have forwarding-table entries covering all public IP Addresses.
* IP Routers at non-backbone sites know all locally assigned network prefixes (200.0.0.XXX and above). If destination IP does not match any locally assigned network prefixes, the packet is routed out into the internet via ISP.
* **Local Routers** (non-backbone) contain a **catchall default entry** covering all nonlocal network. This entry is used for packets destined to addresses with non-local prefixes.
* IP Routers, unlike Ethernet Routers, do NOT have a flooding delivery mechanism as a fallback.
* **Forward-table-construction Algorithms** (Ch9):
  * when implemented by a group of routers under common management:
    * distance-vector
    * link-state
  * when implemented by a group of routers not under common management:
    * routers exchange information via **Border Gateway Protocol (BGP)**
      * BGP bases routing on :
        * Technical Information (how and where route)
        * Policy Information (legal or commercial specs)
* Note: residential routers involve *network address translation** (aka IP masquerading)
* Shortcomings: 
  * IP Layer only supports sendint to a specific host and not the application running on the host.
  * IP Routing is best-effort mechanism and does not guarantee packet delivery; packets do get lost.
  * IP Routing does not guarantee data arrival in order; it can arrive out of order.

### Transport (Layer 4)
* Transmission Control Protocol (TCP) is the most popular Transport Layer (L4) mechanism:
* TCP adds these features:
  * reliability: TCP numbers each packet, and causes packet retransmission if a packet is lost. Receiver acknowledges data arrival.
  * connection-orientation: manages connection so application does not have to.
  * stream-orientation: TCP buffers and fragments data appropriately for the network so the application does not have to do that.
  * port numbers: used to specify source and destination applications on the hosts.
  * throughput management: TCP maximizes throughput while avoiding network congestion.
* TCP endpoints are sockets addresses consisting of **<host,port>** attributes.
* **Servers* open sockets and listen for the connections to those sockets.
* **Client** initiates a connection to a server.
* Web Browsing: done via TCP Connection using a server socket with socket address **<server_ip, application port>** 
* **Sliding Windows Algorithm**: 
  * keeps multiple packet in route at the time.
  * **window size** is a number of packets simultaneously in transit.
  * Initiates transmission with a specific number of packets (windows size); for each received acknowledgement, a new packet is transmitted.
  * minimized the **store-and-forward** delay and **propagation** delay - as a result of windowing they count once for the entire windowful and not per packet.
  * provides automatic brake on congestion - queue at any switch/router cannot exceed the **window size**; as opposed to **constant-rate** transmission which causes queue overflow once available bandwidth drops.
* Ideal Window Size: a window of packets that takes one round-trip (why round trip? round - meaning packets get sent one way acks the other? that's not really a round trip - bad terminology choice. also ACK is sent per packet not window so the explanation is poorly worded).
  * TCP slowly raises the window size until packet loss occurs. If a packet loss occurs, the window size is cut in half and the window climb resumes which produces a sawtooth graph of "window size vs time" that oscillates around the optimal window size.
  * The window size optimization maximizes the available bandwidth, and limits the packet-loss events; reduces congestion as a result.
* **head-of-line blocking**: TCP is problematic for real-time applications since losing a packet means the rest of the packet train has to wait for the re-transmission of the lost packet.
  * **UDP** is more suitable for real time applications since:
    * also consists of host,port pairs and includes checksum.
    * **UDP** omits these TCP features:
      * no connection is setup.
      * no lost-packet detection.
      * no automatic timeout/re-transmission.
      * application must manage packetization (fragmentation?)
* **Real-time Transport Protocol RTP** sits above UDP and adds additiona support for voice and video applications.

### Transport Communications Patters:
* Two classic traffic patterns:
  * **interactive/bursty** communications (ssh, telnet) - long idle times between short bursts.
  * **bulk file transfers** - downloading a webpage, or scp a file over ethernet.

### Content Distribution Network (CDN):
* CDN Network replicates site's content over multiple datacenters (aka Points of Presence PoP, nodes, access points, edge servers).
* Users are served by nearest datacenter.
* Data is categorizes as:
  * **static content** - the data like uploaded videos, ads and such that don't change over time.
  * **dynamic content** - the data like comments, blog posts and such that change over time.
* Depending on CDN strategy, both dynamic and static content may get replicated among the data centers (aka edge servers).
* Finding edge server closest to the user; 3 techniques are used:
  1. edge servers are given different IP Addresses and DNS is configured to provide the users the IP Addresses of the closest edge servers.
  1. each server has the same IP address and anycast routing is used to route traffic from the user to the closest edge server.
  1. for HTTP application, a centralized server looks up the location of the user and redirects the web page to the closest edge server.

### Firewalls
* **Firewall** - a mechanism that blocks connections deemed potentially risky; originated outside the site.
* its common to block incoming connections to an ordinary workstation/host since such host is not a server and ordinary workstations do not need to accept connections from the internet.
* **router-based firewall**: routers have built-in firewalls which block all incoming traffic unless the traffics' destination port is listed in the router "open" and destined to a server. For non-servers, typicall all inbound connections are blocked.
* **per-host firewall**: used on the workstations in addition to **router-based firewalls** to block all inbound connection to the host and even outbound connections when applicable.
* **Network-address translation** - implemented by routers to provide firewall protection and to conserve IPv4 addresses.