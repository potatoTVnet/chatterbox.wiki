# Simple Java Chatterbox

This is a very simple chatterbox that runs in the console and is written in Java. It supports multiple users connected to one server, which all chat in the same room.

## How to use the chatterbox:

1.  Start the server2 class and enter the port as a starting parameter:
Example parameter list: 8080

2. Start any number of client2 instances and connect them to the server:

* Enter the IP address of the server as the first parameter, if you run both on the same machine, it is localhost. In a LAN you can use the IP adresses of the computers, if you want to communicate online, you have to do some port forwarding in your Routers settings.
* Enter the port of the server as the second parameter
* choose a nickname and enter it as the third parameter. If a user already has that nickname, a random number will be put at the end of your name.

3. start chatting! Please not that all communication is not encrypted and this application is not suitable for sharing any personal or sensitive information through a network. If you want to disconnect from the server, type "/quit" or kill the program. All other users will be notified when you disconnect, drop connection or reconnect.

## Information on this project:
This chatterbox was created as a university lab project and can be reused, modified or extended if you credit the original authors. 

