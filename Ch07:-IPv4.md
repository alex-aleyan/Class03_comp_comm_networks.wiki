### 7.8 DNS (Domain Name System)
* DNS : permits users the luxury of not needing to remember numeric IP
addresses.
* makes it easy to move services from one server to another with a different IP address; as users will locate the service by DNS name and not by IP address.
* DNS supports a wide variety of queries:
  * **A record query**:queries for IPv4 addresses.
  * **AAAA record  query**: queries for IPv6 addresses.
  * **NS record  query**: used to identify the “name servers” that answer DNS queries.
* The IP Address of host's DNS Server is a core startup configuration (see DHCP Dynamic Host Configuration Protocol below) of an Internet-connected workstation w/o which finding another host is impossible (unless hostname to ip resolution is stored statically in the host tables ``/etc/hosts``
* Most DNS traffic performed over UDP, but TCP option is supported.
* DNS database is
  * distributed - each domain is responsible for maintaining its own DNS servers to translate names to addresses.
  * hierarchical - example using ``intronetworks.cs.luc.edu``
    * ``edu`` - top level domain (TLD) spanning educational institutions in US.
    * ``luc`` - Loyola Unviersity of Chicago.
    * ``cs``  - Computer Science Dept within the Loyola University.
    * ``intronetworks`` - the **hostname** associated to a specific IP Address.
    * in this example, each domain name correspond to a host machine 
      * ``luc.edu`` is a host machine.
      * ``cs.luc.edu`` is a host machine. 
      * ``intronetworks.cs.luc.edu`` is a host machine.
* Top-Level Domains are approved by ICANN and are broken into 2 categories:
  * **generic**: anyone can apply for a subdomain of a generic Top-Leve Domain.
  * **sponsored**: sponsoring organization determines who can be assigned a subdomain of a sponsored Top-Level Domain.
* **Domain Registrars** leases domain names to companies and individuals.
* Full tree of all DNS names and prefixes is divided administratively into **zones**
  * a **zone** - an independently managed subtree minus any subtrees that have been placed into their own subzone.
  * Each **zone** has its own **root DNS name** which is the suffix of every DNS name in the zone.
* **authoritative nameserver** for a zone:
  * maintains the **resource records** a.k.a **RR** for its zone
    * stores **A records** containing IPv4 addresses.
    * stores **NS records** used to find sub-zones of the zone.
  * each zone has at least 2 (for redundancy) of its own **authoritative nameserver**. 
  * authoritative nameserver not required to be part of the organization that manages the zone
  * a server can be the authoritative nameserver for multiple unrelated zones. 
* **root nameservers**:
  * handle the root zone (represented by the DNS name that is the empty string) of the DNS tree.
  * contain only **NS records** identifying the **nameservers** for all the **immediate subzones**. 
  * The IP addresses of the root nameservers are widely distributed with these DNS names:
    * a.root.servers.net - m.root-server.net
* Original DNS lookup algorithm (sends way too much traffic) used to find IP Address of ``intronetworks.cs.luc.edu``
  * host contact **root nameserver** to find the nameserver for **edu zone**
  * **root nameserver** looks up its **NS records** for this information.
  * host then queries the **nameserver** of **edu zone** to determine the **nameserver** of the **luc.edu**.
  * the **nameserver** of the ``.edu`` **zone** looks up its **NS records** to determine the address of the ``luc.edu``.
  * host then queries the **nameserver** of ``luc.edu`` **zone** to determine the **nameserver** of the ``cs.luc.edu``.
  * the **nameserver** of the ``.luc.edu`` **zone** looks up its **NS records** to determine the address of the ``cs.luc.edu``.
  * host then queries the **nameserver** of ``cs.luc.edu`` **zone** to determine the **nameserver** of the ``intronetworks.cs.luc.edu``.
  * the **nameserver** of the ``.cs.luc.edu zone`` looks up its **NS records** to determine the address of the ``intronetworks.cs.luc.edu``.
* **resolvers** a.k.a **non-authoritative nameservers** or **recursive nameservers** - a host charged with looking up DNS names on on behalf of a user/users.
  * Most **ISP** and **companies** utilize a **resolver** to handle customer's DNS needs.
  * The **IP Addresses** of **resolvers** are supplied via **DHCP options**.
  * **resolvers** are default choice for DNS services.
  * resolver keeps large cache of domain names that have been requested and is stored for duration determined by the **authoritative nameserver**.
  * **Public DNS Resolvers** are the ones not provided by the **ISP** or a **company**.
    * advantage of using **Public DNS Resolver** is that **ISP** cannot track your DNS queries.
    * disadvantage of using **Public DNS Resolver** is that **Public DNS Resolver** now tracks your DNS queries.
  * When query for a nonexistent DNS name is submitted to resolver, the resolver will either:
    * return an NXDOMAIN error message
    * return the IP Address of a designated Web Server.
  * **Recursive** vs **Non-Recursive** DNS lookups:
    * if A sends query to B and the query is:
      * **recursive**-  B takes over until it can resolve the name.
      * **non-recursive** - B finds the A record and returns the address, or if it can't find the A record, it returns the NS record of the next step sub-zone.
  * **DNS Response** consists of:
    * ANSWER section - contains the resolved name to IPv4 address information.
    * AUTHORITY section - contains the DNS names of the authoritative nameservers responsible for the original DNS name in question.
    * ADDITIONAL section (optional) - contains information the sender thinks is related; for example, this section often contains A records for the authoritative nameservers.
  * CNAME (Canonical Name)
    * any IP Address can only correspond to a single CNAME.
  * other DNS requests:
    * **reverse DNS** - takes IP and returns name.
    * **PTR Record**
    * **MX Record** Mai Exchange Record
  * UNIX: 
    * An application running on a host can query a DNS resolver via library calls (see ``getByName()``).
    * IPv4 address of local DNS resolver kept in ``/etc/resolv.conf`` (the content of this file is typically updated by DHCP service at the time the host received its IPv4 address).
    * Host may run a **stub resolver** a.k.a **DNS Forwarders** locally (see ``dnsmasq`` service). **Stub Resolver** requires to know the address of site/public resolvers which are often configured statically or via DHCP.
 
### 7.9 ARP (Address Resolution Protocol)
* **ARP** is based on the idea of host A broadcasting an ARP query containing the host B’s IPv4 address, and the host B answering it with its LAN address thus letting host A learn host B's MAC address. 
* If host/router finds that the packet's **destination IP address** matches the **network address** of one of its interfaces, the host/router delivers the packet via the **LAN** (probably **Ethernet**) meaning the host/router looks up the **LAN address (MAC address)** corresponding to Destination IP.
* The MAC to IP mapping is done via **Address Resolution Protocol (ARP)**
  * **ARP** utilizes LAN-Level broadcast (LANs w/o physical broadcast like ATMs utilize a special server).
  * **ARP** in action:
    * host A sends out a **broadcast ARP Query ("who has Destination IP")** message .
      * This query contains host A' own IP Address and LAN Address (MAC).
    * All hosts on a LAN receive this **broadcast ARP Query** message. All hosts update their ARP Cache for host A with IP and LAN addresses found in **broadcast ARP Query** sent by host A
    * The host B configured with the **Destination IP Address** sends a unicast with **ARP response ("is at")** message to host A using host A's **LAN Address** learned from the received **broadcast ARP Query** sent by host A.
    * Result: 
      * host A has an **<IP, LAN> entry** in its **ARP Cache** corresponding to host B's **IP** and **LAN** address.
      * host B has an **<IP, LAN> entry** in its **ARP Cache** corresponding to host A's **IP** and **LAN** address.
* **ARP Cache Entries**:
  * these entries eventually expire (entries last 30 sec to 10 mins).
  * When entries expeire, a repeat ARP Query is sent via unicast to the expired Ethernet Address on record.
  * To examine **arp cache** on linux, use ``ip -s neigh`` command.
* Note: IP Addresses are usually learned thru higher-level protocols.
* **self-ARP** or **gratuitous ARP** is a traditionall **Duplicate Address Detection** (doesn't always work): 
  * **self-ARP** implemented by hosts on startup; a host A on boot sends an ARP Query "who-has this IP Address?"
    * If an answer is received, the IP Address is already taken.
* **Address Conflict Detection** (ACD):
  * an improved **Duplicate Address Detection** mechanism.
  * In Action:
    * Host A sends out 3 ARP Queries for its IP Address with source IP Address set to all zeros.
    * Other hosts that see these 3 Queries know not to update their ARP Entries due to zeros in source IP Address field.
    * If Host A does not receive any ARP Replies from other hosts (meaning the IP Address is not in use by other hosts), host A sends out 2 more ARP Queries for its new address with the source IP filled with the IP Address host A desires.
    * Other hosts that receive the host A's ARP Queries with the source IP Address not set to zeros update their ARP Cache.
* **Proxy ARP**: 
  * Host A sends an ARP Query containing IP Address of host B, when other hosts see the message and find the ARP Cache entry with host B IP and MAC, they respond to the ARP Query on behalf of host B.
  * Used in Modile IP to intercept traffic addressed to "home address' of a mobile device and then to forward the traffic to that device.
  * **ARP Proxies** can cause a flood of traffic when many hosts respond to an ARP Query on behalf of the same host B.
* **ARP Spoofing**:
  * a malicious host waits for host A to go down/reboot. 
  * Once host A goes down, the malicious host sends ARP Queries to take over host A's IP Address.
  * When somebody tries to connect to Host A using their security credentials, the malicious host received the secure data.

### 7.10 DHCP (Dynamic Host Configuration Protocol):
* **DHCP**: a host at startup broadcasts a query containing host's **MAC Address (LAN Address)** for the server to provide an **IP Address** (Reverse of **ARP**).
* **DHCP** - most common mechanism by which hosts are assigned their **IP addresses** based on the host's MAC address.
* **DHCP** started as **Reverse ARP (RARP)**; evovled into **BOOTP**, and then into **DHCP**
* **DHCP** message typically includes these **minimal network configurations**:
  * **IP Address**.
  * **Subnet Mask**.
  * **Default Router**.
  * **DNS Server**.
* Typical home **Router** combines in itself:
  * **NAT Router**
  * **Ethernet Switch**.
  * **WI-FI Access Point**
  * **DHCP Server**.
  * **External Port**.
    * Connects to **ISP**.
    * uses **DHCP** as a **client** requesting an **IP Address** for the **router** from **ISP**.
  * **Internal Ports**.
    * Connected together by an **ethernet switch**
    * Internal Ports connected to external port using **NAT Translation**.
    * internal ports can thus be assigned an arbitrary non-public IPv4 address block (ex: 192.168.0.0/24).
    * The NAT router contains a DCHP server enabled by default that will hand out IPv4 addresses to everything connecting from the internal side.
    * if a second NAT router is also connected to the network, two operating DHCP servers on the same subnet will cause chaos - easily fixed by disabling one of the DHCP servers.
* **DHCP** and **Routing**
  * **DHCP RELAY** (aka BOOTP Relay; has to be specially enabled on the router.): 
    * The router receives the DHCP broadcast message from a host, and notes the subnet address of the arrival interface. 
    * The router then relays the DHCP request, together with this subnet address, to the designated DHCP Server; this relayed message is sent directly (unicast), notbroadcast. 
    * Because the subnet address is included, the DHCP server can figure out the correct IPv4 address to assign.