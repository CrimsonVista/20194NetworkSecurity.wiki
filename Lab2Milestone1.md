# Lab 2 Milestone 1: Cryptographic Handshake

|||
|---|---|
| Assigned | 11/7/2019 |
| Due | 11/14/2019 |
| Points | 100 |

# Overview

Building on top of our reliable layer (poop), we're going to create a secure layer similar to TLS or Kerberos.

Unfortunately, given that so many teams have slackers, we are going to do this assignment partially in groups and partially individually. Each individual will make an independent submission.

# Setting up the Stack

In the previous lab, you set up a connector in Playground for Poop. This time, you will create a two-layer stack. You will need poop included, even if you have a separate individual poop layer. In your module's `__init__.py` instead of creating a Stacking Factory with one protocol, it will have two:

    SecureClientFactory = StackingProtocolFactory.CreateFactoryType(poopClient, secureClient)
    SecureServerFactory = StackingProtocolFactory.CreateFactoryType(poopServer, secureServer)

    secureConnector = playground.Connector(protocolStack=(
        SecureClientFactory(),
        SecureServerFactory()))

# Creating a Design and A Name

This part can be done as a team. Decide if you want a TLS or Kerberos style protocol. For this phase, you only need to define the handshake that establishes the cryptographic keys necessary for a secure channel.

# Implement the Handshake

This must be done individually. Based on your team's design, each member of the team implements the protocol. You SHOULD test with each other to ensure compatibility and correctness. You can even share unit tests with each other.

# Propose a PRFC draft

The team collectively must create the draft to propose to other teams of the PRFC. Each team still has one PRFC member.

# TODO more