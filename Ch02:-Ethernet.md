### 2.4: Ethernet Switches
* Only valid packets are forwarded; collisions are not propagated. 
* **collision domain** - the region of an Ethernet in between switches; a given collision propagates only within its collision domain.
* all the collision-detection rules (including the rules for maximum network diameter) apply only to collision domains, and not to the larger “virtual Ethernets” (created by stringing collision domains together with switches).
* switched Ethernet more resistance to eavesdropping than a non-switched (eg hub-based) Ethernet since traffic that does not flow where it does not need to flow.
  * still vulnerable to attackers flooding the network with fake source addresses forcing switches into fallback-to-flooding mode.
* the topology for a switched Ethernet is in principle required to be loop free.
* **spanning-tree**: loop-detection protocol and algorithm which automatically “prunes” the network topology to make it loop-free while allowing the pruned links to be placed back in service if a primary link fails.
* **switches** use **datagram forwarding** to build their **forwarding tables** without any cooperation from ordinary, non-switch hosts.
  * a **switch** starts out with an empty **forwarding table**, and then incrementally builds the
table through a **learning process**. If a switch does not have an entry for a particular destination, it will fall back to flooding (known as transparent bridging).
* switch learns address locations as follows:
  * for each interface, the switch maintains a table of physical (MAC) addresses that have appeared as source addresses in packets arriving via that interface. 
  * The switch thus knows that to reach these addresses, if one of MACs later shows up as a destination address, the packet needs to be sent only via that interface. 
  * Specifically, when a packet arrives on interface I1 with source address S and destination unicast address D, the switch enters S1,I1 into its forwarding table.
  * To deliver the packet, the switch looks up the destination D in the forwarding table. 
    * If there is an entry D,I2 with I2!=I1 – that is, D is known to be reached via interface I2 – then the switch forwards the packet out interface J. 
    * If I2=I1, that is, the packet has arrived on the same interfaces by which the destination is reached, then the packet does not get forwarded at all; it presumably arrived at interface I1 only because
that interface was connected to a shared Ethernet segment that also either contained D or contained another
switch that would bring the packet closer to D. If there is no entry for D, the switch must flood the packet out all interfaces I2 with I2!=I1; this represents the unknown-destination fallback to flooding. 
  * After a short while, the fallback-to-flooding alternative is needed less and less often, as switches learn where the active hosts are located. (forwarding tables also include timestamps, and entries are removed if they have not been used for, say, five minutes.)
* Switches do not automatically discover directly connected neighbors; Switch does not learn about a host until the host transmits a packet.
* As the switched Ethernet grows, broadcast traffic comprises a larger and larger percentage of the total traffic forcing the network to be moved to a routing architecture.
  * rule of thumb to have no more than 1000 hosts per LAN.

### 2.5: Spanning Tree Algorithm and Redundancy
* **spanning tree** a switch-to-switch protocol to construct a subset of the switch-connections graph that has no loops and yet allows reachability of every host. 
  * Once the spanning tree is built, links that are not part of the tree are disabled.
  * if a link fails, a new tree is constructed, and some formerly disabled links may now return to service.
* if you form a loop, packets with destination not already present in the forwarding tables will circulate endlessly. 
* As long as the topology has loops and broadcast is enabled, broadcast packets might circulate
forever.
* physically loops allow redundancy – if one link breaks there is still 100% connectivity.
* In Actions:
  * The switches first elect a root node (siwtch with smallest ID).
  * If a given segment connects to two switches that both connect to the root node: 
    * the switch with the shorter path to the root is used; 
    * in the event of ties, the switch with the smaller ID is used. The simplest measure of path cost is the number of hops, though current implementations generally use a cost factor inversely proportional to the bandwidth (lasrger bandwitch = smaller cost).
* Switches use Bridge Protocol Data Units (BPDUs) sent to Multicast Address 01:08:c2:00:00:00 which contains:
  * switch ID
  * ID of the root switch
  * pathcost to the root switch.
* Switches process BPDUs looking for:
  * a switch with a lower ID than the receiving switch already knows.
  * a shorter path to the existing root.
  * an equal-length path to the existing root, but via a neighbor switch with a lower ID (the tie-breaker
rule). If there are two ports that connect to that switch, the port number is used as an additional
tie-breaker.
* When a switch sees a new root candidate, it sends BPDUs on all interfaces, indicating the distance. The
switch includes the interface leading towards the root.
* Once the process stabilizes, each switch knows:
  * its own path to the root.
  * which of its ports any further-out switches will be using to reach the root.
  * for each port, its directly connected neighboring switches
Switches prune their ports based on these rules:
  * enable the port via which it reaches the root
  * It enables any of its ports that further-out switches use to reach the root.
  * If a remaining port connects to a segment to which other “segment-neighbor” switches connect as well, the port is enabled if the switch has the minimum cost to the root among those segment-neighbors, or, if a tie, the smallest ID among those neighbors, or, if two ports are tied, the port with the smaller ID.
  * If a port has no directly connected switch-neighbors, it presumably connects to a host or segment, and
the port is enabled.

