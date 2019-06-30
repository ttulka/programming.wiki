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

#### Data Link Layer
The data link layer transforms the physical layer, a raw transmission facility, to a reliable link. It makes the physical layer appear error-free to the upper layer (network layer).
- **framing** (divides the stream of bits received from the network layer into manageable data units called frames),
- **physical addressing**,
- **flow control**,
- **error control**,
- **access control*.

#### Network Layer
The network layer is responsible for the source-to-destination delivery of a packet, possibly across multiple networks (links).
- **logical addressing**,
- **routing**.

If two systems are connected to the same link, there is usually no need for a network layer. However, if the two systems are attached to different networks (links) with connecting devices between the networks (links), there is often a need for the network layer to accomplish source-to-destination delivery.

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

![TCP/IP Model](https://raw.githubusercontent.com/ttulka/programming/master/asserts/tcp-ip-model-addresses.png)





## References
- Behrouz A. Forouzan: TCP/IP Protocol Suite (4th)