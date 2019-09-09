# Part A: Adding a Hammer
Read through the sample code of the given escape room and modify the code such that you can add a hammer that you can then 'get' and thus add to your inventory. This is a relatively easier part of the assignment and will judge your ability to read through the code and modify it to fit a given specification
# Part B: Using Aysncio
### Part 1: Difference between Aynscio and Sockets
In the previous exercise we used sockets as the API to connect to server or have a client connect back to us. Sockets while powerful do have standout drawback; they block the code. Lets look at at a quick and small example to really understand this issue.
Lets consider a client and server that are communicating with each other, if the server is waiting on the client to send data (as you did in the previous exercise), the socket blocks all other code execution from occurring until the server receives data from the client. This is where Asyncio comes into the picture.
### Part 2: Event driven Asyncio
The Python3 documentation describes Asyncio as a library that allows you to write concurrent code. What this essentially boils down to, is the ability to do multiple things while you 'wait' for a certain even to trigger. Referring back to our previous example, unlike with sockets, code written with asyncio allows you to perform different tasks while 'awaiting' a certain input to be received (from something like a client or server).
This is very similar to interrupts in microprocessor execution where the microprocessor continues to execute its current instruction but stops and handles an interrupt when it sees an Interrupt Request. 
### Part 3: What is a transport object
Those of you who read the assigned reading, (if you haven't already, please go read it) would have noticed something called a transport object. This transport object is the API through which you can send and receive data over a network.
In the sample code that was given to you, you used to `stdin` and `stdout` to send and receive data. In the case of Ex2, you used the socket API to send and receive data. Here, things are a little different, with asyncio you can use the `transport.write` methods to send data and you use the `data_received` method to read data. But a question that may have risen by now is, 'Well, where does this transport object come from?'
The answer to this question is Asyncio itself. When you connect to a server or client, Asyncio calls the connection_made method of your class and returns a transport object which allows you to send data over the network. This is why a lot of the code you've seen in the docs looks like:

`def connection_made(self, transport):`

      `    self.transport = transport       ` <- This is object through which you send data
### Part 4: This is totally different from sockets, what is going on?!
Like it was stated, Asyncio is 'event driven', when you create an instance of your server or client, Asyncio generates an instance of your server class and first calls the `connection_made` method and returns the transport object with which you can read or write data over the network. 
The `data_received` method gets called when either you client or server instance "receives" data. Thus with this event driven you can program a server or client to be far more responsive and quicker in its execution. 
This is a very important concept that you must understand, if you do not, come talk to the TA or the professor and get this concept cleared.
### Part 5: Switching to Asyncio
This is where the meat of the assignment lies, you have to create a Escape Room Server and Client using Asyncio. 
There are five major steps of the assignment:
1. First connect to the autograding server on 192.168.200.52:19003
2. The Autograder will ask you to Submit some details. YOU MUST provide a string in the format of:
   "STRING,{Your name},{Email},{Team Number},{Port number of YOUR Escape Room Server}"
3. Your Asyncio Room client will send a string of commands to walk through the Escape Room
4. The Autograder will then connect to your Escape Room server as specified through the String you sent in step             
   two
5. The Autograder will then walk through the Escape Room on your server and send the result to your client. 

# Grading
As of now, there is specified rubric for the grading. This wiki will be updated to reflect any changes made to the grading.