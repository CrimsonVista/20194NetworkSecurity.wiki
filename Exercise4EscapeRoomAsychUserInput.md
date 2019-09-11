# Exercise 4: Escape Room with Asynchronous Operations

|||
|---|---|
| Assigned | 9/11/2019 |
| Due | 9/16/2019 |
| Points | 25 |

## Overview

In this exercise, you're going to learn how to do "two things at once" in asyncio. It involves co-routines, so prepare to have your mind blown.

## Part 1: Create a key

Add a new item to the game called "key" and change the door to unlock only with the key (not the hairpin). For a first test, just put the key immediately in the room and make it visible and gettable.  You should be able to exit the room in three commands: `get key`, `unlock door with key`, and `open door`

## Part 2: Create a flying key!

Now you're going to create a flying key (think the flying keys in Harry Potter and the Sorcerer's Stone). As a first test, make the _key_ invisible, then make a flying key visible but _not_ gettable.

Instead, add a new command `hit` and make the flying key `hittable` with a hammer (similar to how the door and chest are openable with certain items).

Once you hit the flying key with a hammer, the flying key needs to "become" a key. You can simply make the key visible and the flying key invisible for this type of exercise.

So, to escape the room:

1. `look mirror`
1. `get hairpin`
1. `unlock chest with hairpin`
1. `open chest`
1. `get hammer in chest`
1. `hit flyingkey with hammer`
1. `get key`
1. `unlock door with key`
1. `open door`

Note I called the flying key: `flyingkey`. We really don't support spaces right now.

## Part 3: The Hard Part

Now comes the hard part. You're going to make the flying key move around to different places. For the escape room code, you'll need to add an attribute like `flying` and enable it to fly to the ceiling, the wall, or the ground. 

You need to modify the `hit` command so you can only hit the flyingkey with the hammer when its on the ground!

That might sound hard, but it's not. The hard part is this:

You have to make the flying key move around on its own, not with commands! The key should move approximately every 3 seconds. When it moves, it should output text about its movement (the player doesn't need to say "look" to see that it moved). 

You will have to use `async def` to create a function that operates independently of the player's movements. 

And that's the real goal of this assignment. To learn to use asynchronous stuff.

## Part 4:

Coming soon.