CONTACT INFO
============

Group Members & Email Addresses:

    Jacob Kulig,   jdku225@uky.edu
    Noella Kule,   nku239@uky.edu
    Shaddai Ngoyi, sng234@uky.edu

VERSIONING
==========

Github Link: https://github.com/shadd-33/371-Project-

Git and GitHub are used for version control and collaborative development. 
Each group member contributes to the project through commits and updates to the shared repository.

GENERAL INFO
============
This project is a multiplayer implementation of the classic Pong game using Python and a
client-server architecture to allow two players to connect and play against each other. Additional clients can connect as spectators and watch the game without controlling a paddle.
 
The server maintains the official game state, including both paddle positions, the ball position, and the score. It sends game-state updates to connected clients approximately 60 times per second. Clients display the game and send player movement input to the server.

TCP sockets, JSON messages, and Python threads are used for communication and connection handling.

Files:
    pong/pongServer.py   The server that hosts the game
    pong/pongClient.py   The client (start screen + game window)
    pong/assets/         Fonts, images, sounds and helper code provided with the project
    requirements.txt     Python libraries needed to run the project
    README.txt           This current file

You can find more information about how to run this program below in the 'Running the Program' Section.

REQUIREMENTS
============

Python 3.12 (hightly recommended)
Pygame 2.5.2 (listed in requirements.txt)
Other Python modules used by the project are included with Python's standard library

INSTALL INSTRUCTIONS
====================
First clone the project repository then navigate to the project directory.
Run the following line to install the required libraries for this project:

`pip3 install -r requirements.txt`

Windows / Linux:
    Python 3.12 works as is. Use `python` or `python3` or 'py' in the commands below.
 
macOS:
    Apple's built-in Python uses Tk 8.5, which cannot read PNG files, so Tkinter will not display 
    the provided PNG logo causing the client to crash on the start screen with an error message: "couldn't recognize data in image file".
    Install Python 3.12 from python.org (the macOS installer includes Tk 8.6 or higher), then run:
 
        python3.12 -m pip install -r requirements.txt
 
    Do not use the newest Python release (e.g. 3.15 or 3.16): pygame 2.5.2 has no prebuilt package
    for it, so the install tries to compile pygame and fails.

RUNNING THE PROGRAM
====================

** Starting the Server **

1. Open a terminal.
2. Navigate to the pong directory: (cd pong)
3. To start the server: 
Windows : python pongServer.py 
macOS : python3.12 pongServer.py

KKeep the server running while clients connect. The server listens on port 5555 and binds to all available network interfaces.

** Connecting the Clients **

1. Open a separate terminal for each player.
2. Navigate to the pong directory. (cd pong)
3. Start the client:
Windows: python3 pongClient.py
macOS : python3.12 pongClient.py

- In the client connection window, enter the server IP address and port number in the connection window.
For players connecting from the same computer, use 127.0.0.1 as the server IP address.
For players connecting from different computers, use the IP address of the computer hosting the server.

- Server Port: 5555
Both players must connect before the multiplayer game can begin. The first two clients are assigned Player 1 and Player 2. Additional clients connect as spectators and can view the game but cannot control a paddle.

** Network Notes **
 
- Clients on different computers must be able to reach the server computer on TCP port 5555.
- If connecting from outside the University of Kentucky network, the UK VPN may be required:
  https://www.cs.uky.edu/docs/users/vpn.html
- Check the server computer's firewall if clients cannot connect.
- The server must remain running for the duration of the game.



GAME CONTROLS
==========

- Up Arrow: Move the player's paddle upward.
- Down Arrow: Move the player's paddle downward.
- R: Request a rematch after the game ends.


REMATCH
=======

When either player reaches five points, the game ends and the clients display the rematch prompt. Each active player can press R to indicate that they are ready. The server starts a new match after both players have requested a rematch. The server resets the scores, paddle positions, ball position, and rematch-ready status.


KNOWN LIMITATIONS / BUGS
==========

- The game supports two active players. Additional connections are spectators and cannot control a paddle.
- If either active player disconnects, the server stops the game and must be restarted before another match can begin.
- Paddle movement is applied in fixed increments of 5 pixels for each movement message received. Therefore, the effective paddle speed depends on how frequently the client sends movement updates.
- The synchronization counter is exchanged between the client and server, but it is not currently used for a separate resynchronization process. The server's game state is authoritative and is sent to the clients.
- Player registration and authentication have not been implemented. (5 pts bonus)
- Client-server messages are not encrypted.

