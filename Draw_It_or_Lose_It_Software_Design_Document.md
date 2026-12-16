# Draw It or Lose It — Software Design Document

**Course:** CS 230  
**Author:** Dalton Watson  
**Version:** 1.2  
**Revision date:** December 9, 2026

## Document Revision History

| Version | Date | Author | Comments |
|---|---|---|---|
| 1.1 | November 25, 2026 | Dalton Watson | Added the evaluation of server hosting, client compatibility, and development tools across desktop and mobile platforms. |
| 1.2 | December 9, 2026 | Dalton Watson | Completed recommendations for the server platform, architecture, storage, memory, distributed networking, and security. |

## Executive Summary

The Gaming Room wants to expand Draw It or Lose It from its current Android-only version into a web-based game that can be accessed from multiple types of devices. The application must organize games, teams, and players while preventing duplicate names and ensuring that only one GameService instance manages the active game data. A Java design using a shared Entity base class, collections, iterators, and the Singleton pattern will provide a reusable foundation for the multi-platform version.

## Requirements

The application must allow each game to contain one or more teams, and each team to contain multiple players. Game and team names must be unique so users can check whether a name is already in use; player names must also be checked before a player is added. Each game, team, and player must receive a unique identifier. Only one GameService object may exist in memory at a time, and the service must provide access to the games it manages.

The game itself has four one-minute rounds. Drawings are revealed gradually and are complete at the 30-second mark; if no team solves the puzzle, remaining teams may each make one guess during a 15-second opportunity.

## Design Constraints

The application will operate in a web-based distributed environment, so clients may connect from different operating systems and devices. The server must maintain the authoritative game state because multiple clients need to see consistent games, teams, players, clues, and timers. Network latency or a temporary connection loss can delay updates or cause a client to display stale information; the application should therefore validate actions on the server and provide a way for clients to reconnect and receive the current game state.

Game, team, and player identifiers must be generated centrally to avoid collisions, while name checks must be performed before adding new objects. The Singleton GameService pattern ensures one service instance within a running application process, but a future deployment across multiple server processes would require shared storage or a distributed coordination mechanism because a Java Singleton alone cannot enforce one instance across separate servers. The application must also protect account and game traffic with authenticated access and encrypted network communication, and its web interface must work across supported browsers and screen sizes.

## Domain Model

The domain model is organized around the Entity base class, which stores the common id and name attributes and provides shared accessors such as getId() and getName(). Game, Team, and Player inherit from Entity, so each type reuses the same identifier and naming behavior instead of duplicating those fields and methods.

A Game contains a collection of Team objects, and each Team contains a collection of Player objects. This represents the required one-to-many relationships: a game can have one or more teams, and a team can have multiple players. GameService manages the collection of games and creates games, teams, and players with unique identifiers. It uses iterators to examine existing objects before adding a new one, returning an existing object when a matching name is found rather than creating a duplicate.

The private constructor, private static instance field, and public static getInstance() method demonstrate the Singleton pattern and ensure callers use the same GameService instance within the application process. The model demonstrates inheritance through the Entity superclass, encapsulation by keeping entity data private and exposing accessor methods, and composition/containment through the game-team-player collections. These principles reduce repeated code, organize related objects, and support the client's uniqueness and game-management requirements.

## Evaluation

The project evaluated Mac, Linux, Windows, and mobile platforms for hosting and accessing Draw It or Lose It. The recommended approach is to host the authoritative game services on a scalable server platform and deliver the player interface through a responsive web application.

- **Mac:** macOS can host web services, but it is designed primarily for desktop use and requires Apple hardware. It is less practical than a dedicated server operating system for a large public deployment.
- **Linux:** Linux distributions such as Ubuntu Server, Debian, and Red Hat Enterprise Linux can run web servers, application services, databases, and load-balancing tools. Linux supports cloud and virtual-machine deployment and horizontal scaling. Ubuntu Server and Debian have no operating-system license fee, although enterprise support may have a cost. Linux administration experience is needed.
- **Windows:** Windows Server supports IIS, databases, virtualization, security controls, and load balancing. Its licensing and possible Client Access License costs can increase deployment expenses.
- **Mobile devices:** Android and iOS are suitable client platforms, but they are not appropriate primary server platforms for a public game service. Players can access the hosted application through a mobile browser.

A responsive web client paired with a separate server platform provides broader device compatibility than limiting the game to one mobile operating system.

## Recommendations

### 1. Server Platform

Ubuntu Server LTS is recommended as the server operating system. It provides a stable long-term support release, broad hardware and cloud-provider compatibility, security updates, and a large support community. It can run the Java application, web server, and database services without a Windows Server operating-system license. The team should use a supported LTS release and keep its packages updated.

### 2. Operating System Architecture

Ubuntu uses the Linux kernel to manage hardware resources and provide process scheduling, memory management, device access, networking, and file-system operations. The kernel operates in privileged kernel space, while the Java game service and other applications run in user space. This separation helps prevent an ordinary application from directly controlling protected hardware or kernel resources.

The operating system follows a layered design. Hardware resources are managed by the kernel; system libraries and services provide interfaces to those resources; and application software runs above those services. Ubuntu commonly uses systemd to start and supervise background services, manage dependencies, and restart services when configured to do so. The Java runtime environment provides the virtual machine and libraries needed to run the game server. The application can be deployed as a managed service or container, with a reverse proxy such as Nginx handling incoming HTTPS connections and forwarding approved requests to the application.

This architecture separates the operating system, web entry point, application logic, and data services. It also makes it possible to update or scale individual components without changing the client applications. Linux supports vertical scaling by assigning more resources to a server and horizontal scaling by adding application instances behind a load balancer.

### 3. Storage Management

The recommended storage system is the Linux ext4 file system for the server's operating-system and application files, combined with a relational database such as PostgreSQL for persistent game data. Ext4 is a mature journaling file system supported by Ubuntu. Journaling helps the file system recover more consistently after an unexpected shutdown. Logical Volume Manager (LVM) can be used when flexible disk allocation, resizing, or snapshots are needed. In a cloud deployment, managed block storage or persistent volumes can provide the underlying disks.

PostgreSQL should store user accounts, game records, teams, players, scores, and other information that must remain available after a server restarts. Relational tables and primary/foreign-key constraints can enforce relationships between games, teams, and players. Unique constraints should help prevent duplicate names within the required scope, while generated primary keys provide unique identifiers. The application should use database transactions when updating related records so that a partial failure does not leave game data inconsistent.

The database should not be treated as a replacement for backups. Automated encrypted backups should be stored separately from the active server, with retention rules and regular restore tests. Logs should be stored and rotated so they do not fill the server's disk. If the game later needs to store drawings, profile images, or other large files, object storage is a better fit than placing those files directly in database rows.

### 4. Memory Management

Linux uses virtual memory to give each process its own protected address space. The kernel maps virtual memory pages to physical RAM and uses paging to manage memory efficiently. This isolation helps keep the Java game service separate from other processes and prevents one ordinary process from directly reading another process's memory. Linux can also use swap space when physical memory pressure becomes high, although swap should not be relied on as a substitute for adequate RAM in a real-time game service.

The Java application runs inside the Java Virtual Machine (JVM), which manages its heap and garbage collection. Objects representing games, teams, players, active sessions, and temporary requests occupy memory while they are in use. The JVM reclaims heap space from objects that are no longer reachable. The team should configure an appropriate heap limit, monitor garbage collection pauses and memory usage, and load-test the service with expected concurrent player counts. The server should avoid keeping unnecessary session or game data in memory indefinitely; persistent information belongs in PostgreSQL, while short-lived data can be cached with clear expiration rules.

If the application is deployed across multiple server instances, each instance has its own memory and its own JVM. The existing Singleton GameService pattern only guarantees one instance inside a single application process. It does not coordinate separate servers. Shared database records and, where necessary, a distributed cache or coordination mechanism must be used to keep the game state consistent across instances.

### 5. Distributed Systems and Networks

A distributed design allows the game clients and server components to run on different devices and operating systems while communicating over a network. Each client should send requests to the same backend API using HTTPS. REST endpoints can handle actions such as signing in, creating a game, joining a team, or retrieving player information. For time-sensitive game updates, a persistent WebSocket connection can deliver timer changes, drawing updates, guesses, and score changes without requiring every client to repeatedly poll the server.

The server must remain the authoritative source for game rules and state. For example, it should validate whether a guess is allowed and whether a round has ended instead of trusting a timer or score calculated by a player's device. This reduces cheating and prevents different clients from showing conflicting results. A load balancer can distribute new connections among application instances. Shared persistent storage, and a message broker or distributed cache if needed, can allow those instances to exchange updates and work from the same game information.

The design also needs to account for unreliable connectivity. A player may lose Wi-Fi, switch from Wi-Fi to cellular service, or close a browser temporarily. The client should show a clear connection status and attempt to reconnect with a controlled retry delay. After reconnecting, it should request the latest authoritative game state rather than assuming that its locally cached state is still correct. Requests that might be repeated after a timeout should use unique request identifiers or other safeguards to avoid creating duplicate teams, players, or guesses. The server should define what happens when a player disconnects during a round, and the game should continue according to server-side rules.

The application depends on several components working together: the client needs network access; the API needs to be available; the application service needs access to the database; and real-time updates need a working connection or a recovery path. Health checks, centralized monitoring, automated backups, and alerts can help identify failures. Redundant application instances and database recovery procedures can reduce downtime, but they do not eliminate every outage. If the database is unavailable, the system should fail safely rather than report that an uncommitted game action succeeded.

### 6. Security

User information should be protected both while it is stored and while it travels between devices and the server. All public connections should use HTTPS with current TLS settings. WebSocket traffic should use the secure WSS protocol. This encrypts account credentials and game communications while they cross public or shared networks. The server should authenticate users before allowing access to account-specific features and enforce authorization checks for every action. For example, a regular player should not be able to use administrative functions or change another player's account information.

Passwords must never be stored in plain text. The application should store passwords using a purpose-built, salted password-hashing algorithm such as Argon2id, or a suitably configured bcrypt implementation. Sensitive configuration values, API secrets, and database credentials should be kept in a protected secrets store or environment-specific configuration, not committed to source control. The database should use least-privilege accounts so the game service can access only the tables and operations it needs. Sensitive data and backups should be encrypted at rest, and access to administrative systems should be limited and protected with multifactor authentication where available.

Ubuntu provides security features that support this design, including user and group permissions, file ownership, firewall controls such as UFW/nftables, security updates, and process isolation. The server should run the application under a dedicated non-root account, expose only required network ports, disable unused services, apply security patches promptly, and restrict SSH access to authorized administrators. Logs should record authentication events and important administrative actions without recording passwords, tokens, or other secrets. Monitoring, vulnerability updates, regular access reviews, and tested backups should be part of ongoing operations. These protections help secure the server, but the application must also validate input, prevent common web vulnerabilities, and keep its dependencies updated.

## Overall Recommendation

Ubuntu Server LTS, a Java-based application service, PostgreSQL, and secure REST/WebSocket communication provide a practical foundation for expanding Draw It or Lose It. This design supports multiple client operating systems, keeps game rules and records centralized, and provides a path to scale as more players join. The Gaming Room should begin with a monitored single-region deployment and add redundancy and additional application instances as actual usage requires.
