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
| | | PETF pick PRFC, establish update protocol |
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
| | | Lab 1: [Reliable Transport PRFC Handshake](Lab1PrfcHandshake) |
| 10/16 - Reliable Delivery Revisited | Slides 07 Layer 4: TCP | DUE: Reliable Transport PRFC Handshake and sample code |
| | | READ: [Crypto Review 1](Readings#Symmetric-Crypto) |
| | | PETF: Pick PRFC |
| | | Lab 1: [Reliable Transport Delivery and Shutdown](Lab1Milestone2) |
| | | Standardize Reliable Transport Handshake |
| 10/21 - Advanced Firewalls and Network Architecture | Slides: 08 Gateways, Firewalls, and Proxies  | DUE: Reliable Transport Handshake |
| | | Lab 1: [Reliable Transport PRFC Delivery](Lab1PrfcDelivery)  |
| 10/23 - Reliable Delivery Revisited | Slides 07 Layer 4: TCP | DUE: Reliable Transport PRFC Delivery and sample code |
| | | READ: [Crypto Review 1](Readings#Symmetric-Crypto) |
| | | PETF: Pick PRFC |
| | | Lab 1: [Reliable Transport Error-correction and Shutdown](Lab1Milestone3) |
| | | Standardize Reliable Transport Delivery |
| 10/28 - Cryptography 1 | Slides: 09: Hashing and Symmetric Encryption |  |
| | | READ: [Crypto Review 2](Readings#Asymmetric-Crypto)  |
| | | Lab 1: [Reliable Transport PRFC Error Correction](Lab1PrfcErrorCorrection)  |
| 10/30 - Cryptography 2 | Slides: 10: Asymmetric Operations and Certificates | DUE: Reliable Transport PRFC Error Correction and sample code |
| | | PETF: Pick PRFC |
| | | READ: [Early TLS (and SSL) Design](Readings#Early-Tls) |
| | | Standardize Reliable Transport Error Correction |
| 11/4 - TLS through version 1.1 | Slides: 11 TLS and Certificates | DUE: Reliable Transport Final |
| | | READ: [Contemporary TLS Design](Readings#Contemporary-Tls) |
| | | Lab 2: [Secure Transport Certificates](Lab2Certificates) |
| | | ATTACKING LEVEL 2: Session Hijacking |
| 11/6 - TLS versions 1.2/1.3 | Slides: 11 TLS | DUE: Secure Transport Certificates |
| | | Lab 2: [Secure Transport Handshake](Lab2Milestone1) |
| 11/11 - IPSec | Slides: 12 IPSec | |
| | | Lab 2: [Secure Transport PRFC Handshake](Lab2PrfcHandshake) |
| 11/13 - Kerberos | Slides: 13 Kerberos | DUE: Secure Transport PRFC Handshake |
| | | PETF: Pick PRFC |
| | | Lab 2: [Secure Transport Bulk Data](Lab2Milestone2) |
| | | Standardize Handshake |
| 11/18 - TLS Visibility and Vulnerability | Slides: 14 TLS Issues | DUE: Secure Transport Handshake |
| | Lab 2: [Secure Transport PRFC Bulk Data](Lab2PrfcBulkData) |
| 11/20 - Kerberos | Slides: 13 Kerberos | DUE: Secure Transport PRFC Handshake |
| | | PETF: Pick PRFC |
| | | Standardize Secure Transport Bulk Data |
| 11/25 - THANKSGIVING BREAK |  |  |
| 11/27 - THANKSGIVING BREAK |  |  |
| 12/2 - HTTPS 2.0 | Slides 14: HTTPS and HTTPS 2.0 | DUE: Secure Transport Final |
| | | READ: Advanced Persistent Threats |
| | | Lab 2: [Secure Transport PRFC Bulk Data](Lab2PrfcBulkData) |
| | | ATTACKING LEVEL 4+: ANYTHING GOES! |
| 12/4 - Zero Trust Networks | Slides: 15 Contemporary Network Architecture | |
| | | Final Project: Playground Network Scan/Analysis |
| | | Extra Credit: Stealing Bitpoints |
| 12/11 - Final (6pm-9pm) | | DUE: Final Project and Stolen Bitpoints |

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