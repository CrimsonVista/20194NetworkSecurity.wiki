# Syllabus
* Computer Science 601.444/644
* Network Security
* Fall 2019
* (3 credits)

***

## Description

### From ISIS
This course focuses on communication security in computer systems and networks. The course is intended to provide students with an introduction to the field of network security. The course covers network security services such as authentication and access control, integrity and confidentiality of data, firewalls and related technologies, Web security and privacy. Course work involves implementing various security techniques. A course project is required.

### From the Instructor
The ISIS description is generic. Here is a more detailed description of what we will cover:

* Secure network protocols in network stacks
* Applied cryptography in network communications
* Network architecture, including firewalls
* Attacks on "secure" networks

Moreover, because so many students do not have a significant engineering background, the first several weeks of the class will cover client-server programming using the Python language.

## Schedule

| Date and Topic | Classroom | Assignments |
|---|---|---|
| 8/29 - Sockets | Teams and VM Setup | READ: [Intro to Python3](Readings#introduction-to-python3) |
| | Form Teams | |
| | | READ: [Intro to Sockets in Python](Readings#introduction-to-sockets-in-python) |
| | | Exercise: [Getting Started](Exercise1GettingStarted) |
| 9/4 - Python3 | Slides: 01 Welcome | DUE: Getting Started  |
| | | Exercise: [Escape Room with Sockets 1](Exercise2EscapeRoomSockets) |
| | | Help Section: Using the auto-grader |
| 9/9 - Asyncio/Protocols | In-Class Sockets Exercises | DUE: Escape Room with Sockets |
| |  | READ: [Intro to Python3's Asyncio](Readings#introduction-to-asyncio) |
| | | Exercise: [Escape Room with Asyncio](Exercise3EscapeRoomAsyncio) |
| 9/11 - Python Co-routines | In-class Co-routines Exercises | DUE: Escape Room with Asyncio |
| | | READ: [Intro to Co-routines](Readings#introduction-to-python-coroutines) |
| | | Exercise: [Escape Room with Asynchronous User Input](Exercise4EscapeRoomAsychUserInput) |
| 9/16 - Intro to Playground | In-class Playground exercises | DUE: Escape room with Async Input |
| | | READ: [Overlay networks, Intro to Playground](Playground) |
| | | Exercise: [Playground Conversion](Exercise5EscapeRoomPlayground) |
| 9/18 - Serialization | In-class Serialization exercises | DUE: Escape Room over Playground |
| | | READ: [Serialization](Readings#serialization) |
| | | Exercise: [Escape room with Packets](Exercise6EscapeRoomPackets) |
| 9/23 - Playground Applications and Bank | In-class bank walkthrough | DUE: Escape Room with Packets |
| | | READ: [Playground Bank Docs](PlaygroundBitpointBank) |
| | | Exercise: [Escape Room with Admission Fee](Exercise7EscapeRoomAdmission) |
| 9/25 - Standards, the IETF, and RFC's | Form PETF | DUE: Escape Room with Admission |
| | PRFC tool | READ: [Intro to technical specifications](Readings#TechSpecs) |
| | | Exercise: [Escape Room PRFC](Exercise8EscapeRoomPrfc) |
| 9/30 - Network Stacks and OSI Model | Slides: 04 Network Stacks | DUE: Escape Room PRFC  |
| | Team bank accounts | READ: [Intro to Protocol Stacks](Readings#ProtocolStacks) |
| | | Exercise: [Standardize Escape Room](Exercise9StandardizeEscapeRoom) |
| | | ATTACKING LEVEL 1: Eavesdropping |
| 10/2 - Ethernet | Slides: 05 Layer 1,2: Ethernet | DUE: Standardize Escape Room |
| | | READ: [Intro to Layer 2](Readings#Layer2) |
| | | Exercise: [Monitor Playground Traffic](Exercise10MonitorPlayground) |
| 10/7 - Internet Protocol (v4 and v6) | Slides: 06 Layer 3: IP | DUE: Monitoring Report |
| | | READ: [Internet Protocol (IPv4) Specs](Readings#IPv4) |
| | | READ: [TCP Specs](Readings#TCP) |
| 10/9 - Transmission Control Protocol | Slides: 07 Layer 4: TCP | |
| | | READ: [Intro to Firewalls](Readings#Intro-To-Firewalls) |
| | | Lab 1: [Reliable Transport Handshake](Lab1Milestone1) |
| 10/14 - TCP/IP, Firewalls, and Eavesdropping | Slides: 08 Gateways, Firewalls, and Proxies | READ: [L7 Firewalls](Readings#Advanced-Firewalls) |
| | | Attacking Level 2: Password Cracking |
| | | Lab 1: [Reliable Transport PRFC Handshake](Lab1PrfcHandshake) (PRFC handshake) |
| 10/16 - Reliable Delivery Revisited | Slides 07 Layer 4: TCP | DUE: Reliable Transport PRFC Handshake |
| | | READ: [Crypto Review 1](Readings#Symmetric-Crypto) |
| | | PETF: Pick PRFC, establish update protocol |
| | | Lab 1: [Reliable Transport Error-free Delivery and Shutdown](Lab1Milestone2) |
| 10/21 - Advanced Firewalls and Network Architecture | Slides: 08 Gateways, Firewalls, and Proxies  | DUE: Reliable Layer Handshake |
| | | Lab 1: [Reliable Transport PRFC Delivery](Lab1PrfcDelivery) (PRFC delivery) |
| 10/23 -  | Slides: 09: Hashing and Symmetric Encryption | DUE: Reliable Transport PRFC Delivery |
| | | PETF: Pick PRFC |
| | | Lab 1: [Reliable Transport Error-handling Delivery and Shutdown](Lab1Milestone3) |
| 10/28 - Cryptography 1 |  | DUE: Company Product Milestone 3 (Technical functionality 1) |
| | In-class Quiz 5: Symmetric Encryption | READ: [Crypto Review 2](Readings#Asymmetric-Crypto)  |
| | | Lab 0: [Team Product Milestone 4](Lab0Milestone4) (Technical functionality 2) |
| | | Help Section: VM Access, Class Switch |
| 10/30 - Cryptography 2 | Slides: 10: Asymmetric Encryption and Authentication | DUE: Reliable Transport Milestone 1 (handshake) |
| | In-class Quiz 6: Asymmetric Encryption | READ: the MACSec protocol [CANCELED] |
| | | Lab 1: [Reliable Transport Milestone 2](Lab1Milestone2) (Ideal Conditions) |
| 11/4 - Catch Up Day | Slides: 05 Layer 1,2: Ethernet | READ: [the IPSec protocol](Readings#Ipsec) |
| | | |
| 11/6 - IPSec | Slides: 06 Layer 3: IP | DUE: Reliable Transport Milestone 2 |
| | In-class Quiz 7: IPSec | READ: [Early TLS (and SSL) Design](Readings#Early-Tls) |
| | | Lab 1: [Reliable Transport Milestone 3](Lab1Milestone3) (Error conditions) |
| | | ATTACKING LEVEL 2: Session Hijacking |
| 11/11 - TLS through version 1.1 | Slides: 11 TLS | [DELAYED to 4/13]: Company Product Milestone 4 (Technical functionality 2) |
| | In-class Quiz 8: TLS version 1.0 | READ: [Contemporary TLS Design](Readings#Contemporary-Tls) |
| 11/13 - TLS versions 1.2/1.3 | Slides: 11 TLS | [DELAYED to 4/13]: Reliable Transport Milestone 3 (Error conditions) |
| | In-class Quiz 9: TLS versions 1.1 and 1.2 | READ: Intro to Certificates and Verification |
| | | [Lab 2: Secure PRFC](Lab2Prfc) |
| 11/18 - Extended Due Date | NO CLASS (obviously) | New Due Date: Reliable Transport Milestone 3 |
| | New Due Date: Company Product Milestone 4 (Technical functionality 2) |
| 11/20 - Kerberos | Slides: 13 Kerberos | [DELAYED to 4/15] DUE: Secure PRFC |
| | | [CANCELED] READ: Intro to Kerberos |
| | | [DELAYED to 4/15] PRFC: Choose Secure PRFC |
| | | [DELAYED to 4/15] Lab 2: Secure Transport Milestone 1 (Key Exchange and Authentication) |
| 11/25 - THANKSGIVING BREAK |  | DUE: Secure PRFC |
| |  | PETF: Choose Secure PRFC |
| |  | START [Lab 2: Secure Transport Milestone 1 (Key Exchange and Authentication)](Lab2Milestone1) |
| 11/27 - THANKSGIVING BREAK| Slides: 12 Certificates | DUE: Secure Transport Milestone 1 (Key Exchange and Authentication) |
| | | START [Secure Transport Milestone 2 (Confidentiality)](Lab2Milestone2) |
| 12/2 - Zero Trust Networks | Slides: 14 Contemporary Network Architecture | DUE: Company Product Milestone 5 (technical functionality 3) |
| | | READ: Advanced Persistent Threats |
| 12/4 - Lab Day | | POSTPONED: Secure Transport Milestone 2|
| | | ATTACKING LEVEL 4+: ANYTHING GOES! |
| 12/11 - Final (6pm-9pm) | | DUE: Stealing Bitpoints |
| | | DUE: Final Exam Report |

READ: [Intro to HTTP](Readings#introduction-to-http)
Slides: 03 The HTTP Protocol

## Grading and Grading Policies

This is going to be a heavy projects class. 

Total Points: 1000

* **Lab Work (750)** 

    * Programming Exercises (150):
        * Escape Room (25)
        * Escape Room with Sockets (25)
        * Escape Room with Asyncio Protocols (25)
        * Escape room with asynchronous user input (25)
        * Basic Web Server and Proxy (25) 
        * Playground Conversion (25)
    * Reliable Delivery Protocol (250):
        * Milestone 1: Handshake (75)
        * Milestone 2: Delivery under ideal (no error) conditions (100)
        * Milestone 3: Delivery under error conditions (75)
    * Secure Delivery Protocol (200):
        * Milestone 1: Authentication and Key agreement (100)
        * Milestone 2: Confidentiality (100)
    * Company Product (150):
        * Milestone 1: Contract (25)
        * Milestone 2: PRFC (25)
        * Milestone 3: Technical functionality 1 (25)
        * Milestone 4: Technical functionality 2 (25)
        * Milestone 5: Technical functionality 3 (25)
        * Use by others (25)
* Communications (100)
    * PRFC Reliable (30)
    * PRFC Secure (70)
* Tests (150)
    * In-class quizzes (100)
    * [Final exam](FinalExam) (50)

A letter grade will be assigned according to this formula: 
* 93% and above:  A
* < 93%:  A-
* < 90%:  B+
* < 87%:  B
* < 83%:  B-
* < 80%:  C+
* < 77%:  C
* < 73%:  C-
* < 70%:  D
* < 60%:  E  

## Materials

There is no assigned textbook for this course. Throughout the course, you will read significant amounts of material from various online sources.

In fact, you should get comfortable learning to use Google, or your favorite search engine, to learn about a topic. _A search engine is considered one of your textbooks._ For some assignments, we will give you specific readings. For others, you will have to learn something by finding your own sources.

Either way, all readings will be linked to this Wiki.

We will also be using GitHub for both distributing class materials, example code, and resources to you and for you to submit your labwork and other assignments to us. Please follow the instructions on your [class GitHub repository](GithubInstructions).

You will also need to write your source code to work in a *nix style environment. You may, for example, use the Windows Subsystem for Linux, a Linux virtual machine, or so forth. In the past, we've had trouble with Mac's, so *use at your own risk*. It is highly recommended to use [Python virtual environments](https://docs.python.org/3/library/venv.html) for some of the configuration.

## Professor
* Seth James Nielson
* Email: sethjn@cs.jhu.edu
* GitHub: sethnielson
* Office: Malone 303, 410-497-7384
* Office hours: MW 1300-1500 and by appointment

## TA
* Karan Dhareshwar
* Email: karandh@jhu.edu
* GitHub: darthsiroftardis
* Office hours: TBD