# Exercise 5: Escape Room over Playground

|||
|---|---|
| Assigned | 9/11/2019 |
| Due | 9/16/2019 |
| Points | 25 |

## Overview

This assignment is pretty easy. You're going to setup Playground, connect to Playground, and connect your Escape Room over the Playground Overlay to an Autograde server there.

And, just to add in a little bit more to the escape room, you'll add in some triggers to the open and unlock chest. Let's do that part first.

## Updating the chest

If you play the Escape room, you'll notice that if you look at the chest, even after unlocking or opening it, it says that it appears to be locked. The code to get the correct description is _already in the sample_. Take a look at `create_chest_description()` and you'll see that it is capable of making a new description correctly.

But, it needs to be _told_ to do so. The description function in the Escape Room is static. It doesn't change dynamically. Rather, upon a trigger being fired, the static description can be changed.

All you need to do for this part of the exercise is add in a trigger to the chest on "unlock" and "open" that update the description. Use the code as a guide. There are other examples there.

## Installing Playground.

We'll do this in class. If you miss class, talk to a teammate.

## Connecting to the Switch

Once you have Playground installed, please connect to the class Playground switch:

* IP: 192.168.200.52
* Port: 9090

Test that you have working functionality by running the Playground echotest demo between you and a teammate on different computers.

We will also walk through some of this in class.

## Conversion

Convert your Escape Room code from Exercise 4 by changing any `loop.create_server` and `loop.create_connection` commands over to the playground equivalents.