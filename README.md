Java Chat Application (Client-Server)

A simple multi-client chat application built using **Java Sockets** and **Swing GUI**. It allows multiple clients to connect to a server and exchange messages in real-time. The application demonstrates core concepts of networking, threading, and GUI development in Java.
Features

	GUI-based client and server applications using **Java Swing**<br/>
	Server accepts multiple clients concurrently using **multi-threading**<br/>
	Real-time group chat with message broadcasting<br/>
	Logs client connections and chat messages on the server<br/>
	Clean and modular code architecture<br/>

💻 Technologies Used<br/>
•	Java (JDK 8+)<br/>
•	Java Swing for GUI<br/>
•	Java Sockets for networking<br/>
•	Multithreading with Runnable<br/>

 How to Run<br/>
Prerequisites:<br/>
•	Java JDK installed<br/>
•	Any Java IDE (e.g., IntelliJ IDEA, Eclipse) or terminal/command line<br/>
**Step 1: Compile all files** <br/>
javac Server.java Client.java ClientHandler.java<br/>
**Step 2: Run the Server**<br/>
java Server<br/>
A GUI window for the server will open. It listens on port 1234.<br/>
**Step 3: Run the Client(s)**<br/>
java Client<br/>
•	Enter a username when prompted.<br/>
•	A client window opens, allowing real-time messaging.<br/>
•	Open multiple clients to simulate group chat.<br/>

Key Classes<br/>
**Server.java**<br/>
•	Launches the server and GUI window<br/>
•	Accepts client connections<br/>
•	Creates a new ClientHandler for each client<br/>
**Client.java**<br/>
•	GUI for the user to send/receive messages<br/>
•	Connects to the server via socket<br/>
•	Sends messages and listens for incoming messages on a separate thread<br/>
**ClientHandler.java**<br/>
•	Handles each connected client on a separate thread<br/>
•	Reads incoming messages and broadcasts them to all other clients<br/>
•	Manages socket and stream cleanup<br/>

![Screenshot 2025-05-28 232210](https://github.com/user-attachments/assets/2bbe4975-b397-4310-8c8a-c870aeae4c49)


