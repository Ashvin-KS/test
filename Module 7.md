# Module 7 — Application Layer

## 7.1 What the application layer does

The application layer is the layer closest to the user. It provides network services directly to application programs.

### Main responsibilities

- Network services for user applications
    
- Naming and directory services
    
- File transfer
    
- Web access
    
- Electronic mail
    
- Network management
    
- Remote login and other distributed services
    

### Important idea

Application-layer protocols define **how software applications talk to each other over a network**.

## 7.2 Client-server model

Most application protocols use the client-server model.

- **Client** requests a service.
    
- **Server** provides the service.
    

Examples:

- Web browser ↔ web server
    
- Mail user agent ↔ mail server
    
- DNS resolver ↔ DNS server
    

## 7.3 Domain Name System (DNS)

DNS translates human-friendly domain names into IP addresses.

### Why DNS is needed

Humans remember names better than numeric IP addresses. DNS provides naming so users can use names like `www.example.com` instead of IP numbers.

## 7.4 DNS hierarchy

DNS is a distributed, hierarchical database.

### Levels

- Root domain
    
- Top-level domains (TLDs): `.com`, `.org`, `.edu`, country codes, etc.
    
- Second-level domains
    
- Subdomains
    

```mermaid
flowchart TD
    A[Root] --> B[Top-level domain]
    B --> C[Second-level domain]
    C --> D[Subdomain]
    D --> E[Host name]
```

### Advantages of hierarchy

- Scalability
    
- Distributed administration
    
- Efficient lookup
    
- Fault tolerance through replication
    

## 7.5 DNS domain names

A domain name is made of labels separated by dots.  
Example: `www.vit.ac.in`

From right to left:

- `in` = country domain
    
- `ac` = category under country domain
    
- `vit` = institution domain
    
- `www` = host name
    

## 7.6 DNS name resolution

DNS resolution can be:

### Recursive query

The DNS server is asked to fully resolve the name on behalf of the client.

### Iterative query

Each server returns the next place to ask.

### Resolver and name server

- **Resolver**: client-side software that asks DNS questions.
    
- **Name server**: answers DNS queries.
    

## 7.7 DNS message format

DNS messages are used for queries and responses.

### Main sections

- Header
    
- Question
    
- Answer
    
- Authority
    
- Additional information
    

### Typical header fields

- ID
    
- Flags
    
- QDCOUNT
    
- ANCOUNT
    
- NSCOUNT
    
- ARCOUNT
    

## 7.8 DNS resource records (RRs)

DNS stores information in resource records.

### Common RR types

- **A**: maps name to IPv4 address
    
- **AAAA**: maps name to IPv6 address
    
- **NS**: name server
    
- **MX**: mail exchanger
    
- **CNAME**: canonical alias name
    
- **PTR**: reverse mapping
    
- **SOA**: start of authority
    

### Example

- `www.example.com -> A -> 93.184.216.34`
    
- `example.com -> MX -> mail.example.com`
    

## 7.9 DNS caching

DNS servers cache answers for a period called TTL.

### Why cache?

- Faster responses
    
- Reduced load on DNS hierarchy
    
- Less traffic
    

### Risk

Cached records may become outdated when TTL expires or records change.

## 7.10 Reverse DNS lookup

Reverse lookup maps an IP address back to a domain name, usually using PTR records.

## 7.11 DNS and ports

DNS usually uses:

- UDP port 53 for normal queries
    
- TCP port 53 for zone transfers and large replies
    

## 7.12 Case study: FTP

FTP = File Transfer Protocol.  
It is used to transfer files between client and server.

### Key characteristics

- Reliable transport using TCP
    
- Separate control and data connections
    
- Two channels:
    
    - Control connection on TCP port 21
        
    - Data connection on TCP port 20 in active mode
        

### Why two connections?

The control connection stays open for commands, while the data connection is opened when files or directory listings need to be transferred.

## 7.13 FTP modes

### Active mode

- Server initiates the data connection back to the client.
    

### Passive mode

- Client initiates both control and data connections.
    
- Useful when clients are behind NAT/firewalls.
    

### Basic FTP sequence

1. Client connects to server control port.
    
2. Client authenticates.
    
3. Commands such as LIST, RETR, STOR are sent.
    
4. Separate data connection is created for transfer.
    

```mermaid
sequenceDiagram
    participant C as FTP Client
    participant S as FTP Server
    C->>S: Control connection on port 21
    C->>S: USER / PASS
    C->>S: RETR / STOR / LIST
    S->>C: Open data connection
    C<->>S: File transfer
```

## 7.14 Common FTP commands

- `USER` username
    
- `PASS` password
    
- `PORT` active mode
    
- `PASV` passive mode
    
- `LIST` directory listing
    
- `RETR` retrieve/download file
    
- `STOR` store/upload file
    
- `QUIT` end session
    

## 7.15 Common FTP replies

FTP server replies are numeric codes.

- 1xx: positive preliminary
    
- 2xx: success
    
- 3xx: need more information
    
- 4xx: temporary failure
    
- 5xx: permanent failure
    

## 7.16 Case study: HTTP

HTTP = Hypertext Transfer Protocol.  
It is the protocol of the Web.

### Main idea

HTTP is a request-response protocol between a client and a web server.

### Features

- Stateless at the protocol level
    
- Uses TCP
    
- Commonly on port 80 for HTTP and 443 for HTTPS
    
- Supports persistent connections in modern versions
    

### HTTP message structure

#### Request

- Request line
    
- Header fields
    
- Blank line
    
- Optional body
    

#### Response

- Status line
    
- Header fields
    
- Blank line
    
- Optional body
    

### Example request

```http
GET /index.html HTTP/1.1
Host: www.example.com
User-Agent: ExampleBrowser/1.0
Accept: text/html
```

### Example response

```http
HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: ...
```

## 7.17 HTTP methods

- GET: retrieve data
    
- POST: send data to server
    
- PUT: replace resource
    
- DELETE: remove resource
    
- HEAD: header only
    
- OPTIONS: supported methods
    
- PATCH: partial update
    

## 7.18 HTTP status codes

### 1xx Informational

### 2xx Success

- 200 OK
    
- 201 Created
    

### 3xx Redirection

- 301 Moved Permanently
    
- 302 Found
    
- 304 Not Modified
    

### 4xx Client error

- 400 Bad Request
    
- 401 Unauthorized
    
- 403 Forbidden
    
- 404 Not Found
    

### 5xx Server error

- 500 Internal Server Error
    
- 502 Bad Gateway
    
- 503 Service Unavailable
    

## 7.19 Persistent vs non-persistent HTTP

### Non-persistent

- One TCP connection per object
    
- More overhead
    
- Older style
    

### Persistent

- One TCP connection reused for multiple objects
    
- Faster and more efficient
    
- Used in HTTP/1.1 and later
    

## 7.20 HTTP cookies

Cookies are used to maintain user state over stateless HTTP.

### Uses

- Session management
    
- Personalization
    
- Tracking
    
- Shopping carts
    

## 7.21 HTTP caching

Browsers and proxies cache web objects to reduce delay and bandwidth use.

### Benefit

- Faster page load
    
- Reduced server load
    

### Risk

- Stale content if cache is not updated properly
    

## 7.22 SMTP

SMTP = Simple Mail Transfer Protocol.  
It is used to send email between mail servers.

### Mail system components

- **MUA**: Mail User Agent
    
- **MTA**: Mail Transfer Agent
    
- **MDA**: Mail Delivery Agent
    

### SMTP characteristics

- Push protocol
    
- Uses TCP
    
- Usually on port 25
    
- Designed for mail transfer, not mail retrieval
    

## 7.23 SMTP mail flow

1. Sender writes email in MUA.
    
2. MUA submits mail to mail server.
    
3. SMTP transfers mail between servers.
    
4. Recipient retrieves mail using POP3 or IMAP.
    

```mermaid
flowchart LR
    A[MUA] --> B[SMTP client/server]
    B --> C[Mail server / MTA]
    C --> D[Recipient mailbox]
    D --> E[POP3 / IMAP retrieval]
```

## 7.24 SMTP commands

- `HELO` / `EHLO`
    
- `MAIL FROM`
    
- `RCPT TO`
    
- `DATA`
    
- `QUIT`
    

## 7.25 SMTP replies

SMTP replies are three-digit status codes.

- 2xx: success
    
- 3xx: intermediate
    
- 4xx: temporary failure
    
- 5xx: permanent failure
    

## 7.26 MIME

SMTP originally supported only simple ASCII text. MIME extends email so it can carry:

- Non-ASCII text
    
- Images
    
- Audio
    
- Video
    
- Attachments
    

### MIME adds

- Content-Type
    
- Content-Transfer-Encoding
    
- Multipart messages
    

## 7.27 SNMP

SNMP = Simple Network Management Protocol.  
It is used to monitor and manage network devices.

### Purpose

- Collect device information
    
- Detect faults
    
- Change configuration
    
- Receive alarms/traps
    

### SNMP architecture

- **Manager**: control station
    
- **Agent**: software on managed device
    
- **MIB**: Management Information Base
    
- **SMI**: Structure of Management Information
    

```mermaid
flowchart LR
    M[SNMP Manager] <-- queries / traps --> A[SNMP Agent]
    A --- B[MIB objects]
```

## 7.28 SNMP operations

- Get
    
- GetNext
    
- GetBulk
    
- Set
    
- Trap
    
- Inform
    

### Trap

A trap is an unsolicited message sent by the agent to notify the manager of an important event.

## 7.29 SNMP messages

SNMP messages include:

- Version
    
- Community or security information
    
- PDU type
    
- Request ID
    
- Error status
    
- Error index
    
- Variable bindings
    

## 7.30 MIB concept

MIB stores management objects in a tree-like structure with object identifiers (OIDs).

### Example idea

A router interface status can be represented as a managed object in the MIB.

## 7.31 Why SNMP is useful

- Centralized monitoring
    
- Fault management
    
- Performance monitoring
    
- Device control
    

## 7.32 Short comparison of the application protocols

|Protocol|Main purpose|Transport|Port|
|---|---|---|---|
|DNS|Name to address translation|UDP/TCP|53|
|FTP|File transfer|TCP|20/21|
|HTTP|Web access|TCP|80/443|
|SMTP|Mail transfer|TCP|25|
|SNMP|Network management|UDP|161/162|

## 7.33 Numerical / exam-style examples — Module 7

### Example 1: DNS record identification

Which record would be used to map a host name to an IPv4 address?

**Answer:** A record.

### Example 2: FTP port question

Which FTP connection uses port 21?

**Answer:** Control connection.

### Example 3: HTTP status code

A page is not found on the server. What code is returned?

**Answer:** 404 Not Found.

### Example 4: SMTP purpose

Is SMTP used to read email or send email?

**Answer:** SMTP is used to send email; reading mail is done using POP3 or IMAP.

### Example 5: SNMP trap

A network switch detects a link failure. What SNMP mechanism alerts the manager?

**Answer:** Trap.

### Example 6: DNS caching

Why does DNS caching improve performance?

**Answer:** It reduces repeated lookups and lowers delay and traffic.

## 7.34 High-yield DNS points

- DNS is hierarchical and distributed.
    
- DNS resolves names to IP addresses.
    
- Recursive and iterative queries are both important.
    
- Cache improves speed but can become stale.
    
- MX records are used for mail exchange.
    

## 7.35 High-yield FTP points

- Control and data channels are separate.
    
- Control port is 21.
    
- Data port is 20 in active mode.
    
- Passive mode is used to handle firewall/NAT issues.
    

## 7.36 High-yield HTTP points

- HTTP is stateless.
    
- Uses request-response model.
    
- Persistent connections reduce overhead.
    
- Cookies add state to web sessions.
    
- Status codes matter in exams.
    

## 7.37 High-yield SMTP and SNMP points

- SMTP sends email, not retrieval.
    
- MIME extends email content.
    
- SNMP uses manager-agent architecture.
    
- SNMP traps are asynchronous alerts.
    
- MIB stores managed objects.
    

---

# Module 6 + 7 Final Revision Sheet

## One-page memory hooks

- **TCP** = reliable + ordered + congestion controlled.
    
- **UDP** = lightweight + no connection + no guarantees.
    
- **Congestion** = too much traffic for the network.
    
- **Traffic shaping** = control burstiness.
    
- **Token bucket** = allows bursts.
    
- **Leaky bucket** = smooth constant output.
    
- **Slow start** = exponential cwnd growth.
    
- **Congestion avoidance** = linear cwnd growth.
    
- **RED** = early packet drop/marking.
    
- **DNS** = names to addresses.
    
- **FTP** = file transfer with separate control/data connections.
    
- **HTTP** = web request-response protocol.
    
- **SMTP** = email transfer protocol.
    
- **SNMP** = monitor and manage network devices.
    

## Common exam traps

- Do not confuse **flow control** with **congestion control**.
    
- Do not say SMTP retrieves mail; it sends mail.
    
- Do not say DNS is centralized; it is distributed.
    
- Do not say UDP has congestion control built in; it does not.
    
- Do not mix up FTP control and data ports.
    
- Do not say HTTP stores user state by itself; cookies provide that state.
    

## Last-minute answer framework

When asked to explain any protocol in FAT:

1. Define it.
    
2. State purpose.
    
3. Give architecture or header.
    
4. Mention working steps.
    
5. Add advantages/limitations.
    
6. Add one diagram or example.
    
7. End with a comparison or use case.
    

## Suggested diagram set to reproduce in exam

- TCP three-way handshake
    
- TCP congestion window growth
    
- Leaky bucket vs token bucket
    
- DNS hierarchy tree
    
- FTP control/data connection flow
    
- HTTP request-response flow
    
- SMTP mail transfer path
    
- SNMP manager-agent interaction
    

---

# Tiny question bank for practice

1. Differentiate TCP and UDP.
    
2. Explain slow start and congestion avoidance.
    
3. What is the role of RED?
    
4. Explain token bucket with a neat diagram.
    
5. Why is DNS hierarchical?
    
6. Explain recursive and iterative DNS queries.
    
7. Draw FTP architecture and explain active/passive modes.
    
8. Write short notes on HTTP persistent connections.
    
9. Explain SMTP mail transfer steps.
    
10. Explain SNMP manager, agent, MIB, and trap.
    

## Short answers to remember

- **Three-way handshake**: SYN, SYN-ACK, ACK.
    
- **UDP header size**: 8 bytes.
    
- **TCP header minimum**: 20 bytes.
    
- **DNS port**: 53.
    
- **FTP control port**: 21.
    
- **HTTP port**: 80.
    
- **SMTP port**: 25.
    
- **SNMP port**: 161.
    

---

# End note

These notes are organized for fast FAT revision and long-answer writing. Rehearse the definitions, the comparison tables, the diagrams, and the numerical examples together, because that is usually enough to build a full answer in the exam.