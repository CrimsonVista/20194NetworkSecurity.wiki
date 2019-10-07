# Lab 1 Milestone 1: Handshake

|||
|---|---|
| Assigned | 10/7/2019 |
| Due | 10/14/2019 |
| Points | 75 |

# Overview

It's time to get started creating a "session" layer for Playground. 

There are a lot of to-do items for this lab, so please pay attention.

# Creating a Playground Network Layer

In real life, putting in a network protocol lower than the application layer requires a device driver. Playground allows you to insert a protocol stack between the wire protocol and the application protocol using a "connector." The basic instructions for inserting a connector can be found [[here | PlaygroundPassthroughQuickstart]].

# Grading

You need to submit a Playground connector module (please refer to the [[playground documentation | PlaygroundPassthroughQuickstart ]] about this topic). This module needs to be in your github in the following location:

    <team_repository_root>/src/lab1/pimp/

The `pimp` directory must be the module as defined in Playground documentation. That is, the `pimp` directory must be able to be copied (or sym-linked) into the `.playground/connectors` directory.

The stack should be associated with **two** aliases:

1. "pimp"
1. "lab1_[github name lower case]"

So, for example, if your github repo was named `NetworkSecuritySpring2019` your pimp should be selectable under the name "lab1_networksecurityspring2019". Again, refer to the Playground documentation for how to set this up. If you don't understand what this means, it is your responsibility to ask. We will use this for automated grading and we expect it to be correct.

Grading for this lab is as follows:

* 25 points for correct client-side three-way handshake
* 25 points for correct server-side three-way handshake
* 25 points for correct handling of dropped or corrupted handshake packets

