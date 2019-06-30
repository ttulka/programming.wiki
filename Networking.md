## TCP/IP Protocol Suite

**Backbone ISPs** provide connectivity between the end users.
- backbone networks are connected by complex switching,
- stations (normally run by a third party) called **network access points (NAPs)**,
- created and maintained by specialized companies.

### Protocols
**Protocol** is a set of rules that governs communication.
- defines _what_, _how_ and _when_ is communicated,
- key elements: _syntax_, _semantics_, and _timing_.

**Syntax** refers to the structure of the data, meaning the order in which they are presented.

**Semantics** refers to the meaning of each section of bits.

**Timing** is _when_ data should be sent, and _how fast_ it can be sent.

### Internet Administration
The **Internet Society (ISOC)** is an international, nonprofit organization to provide support for the Internet standards process.

The **Internet Architecture Board (IAB)** is the technical advisor to the ISOC. The main purposes of the IAB are to oversee the continuing development of the TCP/IP Protocol Suite and to serve in a technical advisory capacity to research members of the Internet community.

The **Internet Engineering Task Force (IETF)** is a forum of working groups managed by the Internet Engineering Steering Group (IESG). IETF is responsible for identifying operational problems and proposing solutions to these problems, also develops and reviews specifications intended as Internet standards.

The **Internet Research Task Force (IRTF)** is a forum of working groups managed by the Internet Research Steering Group (IRSG). IRTF focuses on long-term research topics related to Internet protocols, applications, architecture, and technology.

The **Internet Assigned Numbers Authority (IANA)**, supported by the U.S. government, was responsible for the management of Internet domain names and addresses until October 1998. At that time the **Internet Corporation for Assigned Names and Numbers (ICANN)**, a private nonprofit corporation managed by an international board, assumed IANA operations.

The **Network Information Center (NIC)** is responsible for collecting and distributing information about TCP/IP protocols.

### The OSI model
The OSI model is composed of seven ordered layers: physical (layer 1), data link (layer 2), network (layer 3), transport (layer 4), session (layer 5), presentation (layer 6), and application (layer 7).

**Encapsulation**: Data part of a packet at level N is carrying the whole packet (data and overhead) from level N + 1.

![OSI Model](https://raw.githubusercontent.com/ttulka/programming/master/asserts/osi-model.png)

#### Physical Layer
The physical layer coordinates the functions required to carry a bit stream over a physical medium.
- responsible for moving individual bits from one node to the next,
- deals with the mechanical and electrical specifications of the interface and transmission media,
- defines the procedures and functions that physical devices nd interfaces have to perform for transmission to occur.

Concerned with the following:
- **physical characteristics** of interfaces and media,
- **representation of bits** (how 0s and 1s are changed to signals),
- **data rate** (the number of bits sent each second),
- **synchronization of bits**,
- **line configuration** (connection of devices to the media),
- **physical topology** (how devices are connected to make a network: mesh, star, ring, bus),
- **transmission mode** (simplex, half-duplex, full-duplex).

**Repeater** is a device that operates only in the physical layer. Signals that carry information within a network can travel a fixed distance before attenuation endangers the integrity of the data. A repeater receives a signal and, before it becomes too weak or corrupted, regenerates and retimes the original bit pattern. The repeater then sends the refreshed signal.
- a repeater forwards every bit; it has no filtering capability.

In a star topology, a repeater is a multiport device, often called a **hub**, that can be used to serve as the connecting point and at the same time function as a repeater.

**Bridge** operates in both the physical and the data link layers. As a physical-layer device, it regenerates the signal it receives. As a data link layer device, the bridge can check the MAC addresses (source and destination) contained in the frame.
- a bridge has a table used in filtering decisions,
- a bridge does not change the physical (MAC) addresses in a frame.

**Two-layer switch** performs at the physical and data link layer; it is a sophisticated bridge with faster for-
warding capability.

##### Routers
A **router** is a three-layer device; it operates in the physical, data link, and network layers. As a physical layer device, it regenerates the signal it receives. As a data link layer device, the router checks the physical addresses (source and destination) contained in the packet. As a network layer device, a router checks the network layer addresses (addresses in the IP layer). 
- bridges change collision domains, but routers limit broadcast domains,
- two networks (LANs or WANs) connected by a router become an internetwork or an internet.

A repeater or a bridge connects segments of a LAN.
A router connects independent LANs or WANs to create an internetwork (internet).

#### Data Link Layer
The data link layer transforms the physical layer, a raw transmission facility, to a reliable link. It makes the physical layer appear error-free to the upper layer (network layer).
- **framing** (divides the stream of bits received from the network layer into manageable data units called frames),
- **physical addressing**,
- **flow control**,
- **error control**,
- **access control**.

#### Network Layer
The network layer is responsible for the source-to-destination delivery of a packet, possibly across multiple networks (links).
- **logical addressing**,
- **routing**.

If two systems are connected to the same link, there is usually no need for a network layer. However, if the two systems are attached to different networks (links) with connecting devices between the networks (links), there is often a need for the network layer to accomplish source-to-destination delivery.

The network layer in the Internet today is a **packet-switched** network. In this type of network, a message from the upper layer is divided into manageable packets and each packet is sent through the network. The packets are assembled at the destination.

#### Transport Layer
The transport layer is responsible for **process-to-process delivery** of the entire message. A process is an application program running on the host.
- **service-point addressing**,
- **segmentation and reassembly**,
- **connection control**,
- **flow control**,
- **error control**.

#### Session Layer (not in TCP/IP)
The session layer is the network dialog controller. It establishes, maintains, and synchronizes the interaction between communicating systems.

#### Presentation Layer (not in TCP/IP)
The processes (running programs) in two systems are usually exchanging information in the form of character strings, numbers, and so on. The information should be changed to bit streams before being transmitted. Because different computers use different encoding systems, the presentation layer is responsible for interoperability between these different encoding methods.
- syntax and semantics of the information exchanged between two systems.

## TCP/IP Protocol Suite
The application layer in the suite is usually considered to be the combination of three layers in the OSI model (session, presentation, and application).

![TCP/IP Model](https://raw.githubusercontent.com/ttulka/programming/master/asserts/tcp-ip-suite.png)

**Link** is a network that allows a set of computers to communicate with each other.

#### Physical Layer
TCP/IP does not define any specific protocol for the physical layer. It supports all of the standard and proprietary protocols. 
- communication is between two hops or nodes, either a computer or router, 
- the unit of communication is a single **bit**.

#### Data Link Layer
TCP/IP does not define any specific protocol for the data link layer either. It supports all of the standard and proprietary protocols.
- two nodes communicate logically at the data link layer, not physically,
- unit of communication however, is a packet called a **frame**.

A frame is a packet that encapsulates the data received from the network layer with an added header and sometimes a trailer. The head, among other communication information, includes the source and destination of frame.

#### Network Layer
The **Internet Protocol (IP)** is the transmission mechanism used by the TCP/IP protocols. 
- IP transports data in packets called **datagrams**, each of which is transported separately. 

Datagrams can travel along different routes and can arrive out of sequence or be duplicated. IP does not keep track of the routes and has no facility for reordering datagrams once they arrive at their destination.

#### Transport Layer
The network layer is responsible for sending individual datagrams from computer A to computer B; the transport layer is responsible for **delivering the whole message**, which is called a **segment**, a user datagram, or a packet, from A to B. 
- a segment may consist of a few or tens of datagrams.

The segments need to be broken into datagrams and each datagram has to be delivered to the network layer for transmission.

The transport layer is represented in the TCP/IP suite by two protocols: **User Datagram Protocol (UDP)** and **Transmission Control Protocol (TCP)** and *Stream Control Transmission Protocol (SCTP)**.

#### Application Layer
The application layer allows a user to access the services of our private internet or the global Internet.
- the unit of communication at the application layer is a **message**.

### Addressing

![TCP/IP Addresses](https://raw.githubusercontent.com/ttulka/programming/master/asserts/tcp-ip-model-addresses.png)

#### Ports
The label assigned to a process is called a **port address**. 
- a port address is 16 bits in length.

Physical addresses change from hop to hop, but the logical and port addresses usually remain the same.

### IP Address v4
Two devices on the Internet can never have the same address at the same time. However, if a device has two connections to the Internet, via two networks, it has two IPv4 addresses. The IPv4 addresses are universal in the sense that the addressing system must be accepted by any host that wants to be connected to the Internet.
- an IPv4 address is 32 bits long,
- the address space of IPv4 is 2^32 or 4,294,967,296.

In **classful addressing**, the address space is divided into five classes: A, B, C, D, and E.

![IPv4 classful addressing](https://raw.githubusercontent.com/ttulka/programming/master/asserts/classful-addressing.png)

![IPv4 classes](https://raw.githubusercontent.com/ttulka/programming/master/asserts/ipv4-classes.png)

The first address, **network address**, is particularly important because it is used in routing a packet to its destination network.
- the network address is the identifier of a network.

A **network mask** or a default mask in classful addressing is a 32-bit number with n leftmost bits all set to 1s and (32 − n) rightmost bits all set to 0s.
- routers in the Internet normally use the network mask to extract the network address from the destination address of a packet,
- when the destination address is ANDed with the default mask, the result is the network address.

![Network mask example](https://raw.githubusercontent.com/ttulka/programming/master/asserts/network-mask-example.png)

In **subnetting**, a network is divided into several smaller subnetworks (subnets) with each subnetwork having its own subnetwork address.

![Subnetting](https://raw.githubusercontent.com/ttulka/programming/master/asserts/subnetting.png)

In **supernetting**, an organization can combine several class C blocks to create a larger range of addresses. In other words, several networks are combined to create a supernetwork. By doing this, an organization can apply for several class C blocks instead of just one. For example, an organization that needs 1000 addresses can be granted four class C blocks.

In **classless addressing**, the prefix defines the network and the suffix defines the host.
- the prefix length in classless addressing can be 1 to 32.

#### All-Zeros Address
When a host needs to send an IPv4 packet but it does not know its own address.
- used by a host at bootstrap time when it does not know its IPv4 address.

#### All-Ones Address: Limited Broadcast Address
The block `255.255.255.255/32`, which contains one single address, is reserved for limited broadcast address in the current network. A host that wants to send a message to every other host can use this address as a destination address in an IPv4 packet.

#### Loopback Addresses
The block `127.0.0.0/8` is used for the loopback address, which is an address used to test the software on a machine. When this address is used, a packet never leaves the machine; it simply returns to the protocol software.

#### Private Addresses
A number of blocks are assigned for private use. They are not recognized globally. These addresses are used either in isolation or in connection with network address translation techniques (e.g. NAT).

| Block         | Number of addresses | Block          | Number of addresses |
| ------------- | ------------------- | -------------- | ------------------- |
| 10.0.0.0/8    | 16,777,216          | 192.168.0.0/16 | 65,536              |
| 172.16.0.0/12 | 1,047,584           | 169.254.0.0/16 | 65,536              |

#### Multicast Addresses
The block `224.0.0.0/4` is reserved for multicast communication.

#### Network Address
The first address (with the suffix set all to 0s) in a block defines the network address. It actually defines the network itself (cabling) and not any host in the network.

#### Direct Broadcast Address
The last address in a block or subblock (with the suffix set all to 1s) can be used as a direct broadcast address. This address is usually used by a router to send a packet to all hosts in a specific network. All hosts will accept a packet having this type of destination address.

### Network Address Translation (NAT)
TBD

## References
- Behrouz A. Forouzan: TCP/IP Protocol Suite (4th)