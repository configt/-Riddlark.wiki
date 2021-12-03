Welcome to the -Riddlark wiki!

2. General guideline
 Riddlark might have 
several instances and in each instance, a group of 2 to 4 players plays against each other 
trying to be the fastest in answering riddles correctly.

Two main phases where the Riddlark DS operates:
1. The phase in which the group is built
2. The phase in which the group plays
Users must be able to interact with the system by using a client application. The client 
applications are capable of interacting with a multi-threaded server application. The 
communication between the server application and the client applications is performed via TCP 
sockets. The software must be written in Java. 

2.1 Functionalities
1. User registration: Given a username and password, a user can be registered in the server
2. User login: Whenever a user wants to interact with the service, he/she must be able to 
establish a connection authenticated by the server
3. Join a group: An authenticated user must be able to join a group
4. Play the game: An authenticated user that is a member of a group shall type the answer 
for the riddle provided by the server as fast as possible


2.2 Group making
 Each group must have between 2 to 4 players
 As soon as a group is built, the clients (players) must be notified
 Clients (players) must notify the server that they are ready to play

 Exemplary scenarios

o Scenario 1
 The server has currently 6 authenticated players 
 The 6 authenticated players communicated their willingness to play
 2 of the players are currently playing
 The server has to create a new group for the 4 remaining players

o Scenario 2
 The server has currently 6 authenticated players 
 The 6 authenticated players communicated their willingness to play
 no players are currently playing
 The server has to create 2 new groups of 3 players

o Scenario 3
 The server has currently 1 authenticated players
 The authenticated player communicated their willingness to play
 The server has to inform the player that he has to wait for other players 
to join

2.3 Playing the game
 The server shall send a synchronized countdown to all the group players (e.g. “Game 
starts in 5, 4, 3, 2, 1 ”)
 The server shall send a riddle in text format to all the clients (players)
o Step 1 - The server can only send a riddle when the count down finishes
o Step 2 - The server can send a new riddle 30 seconds after the previous riddle but 
only to the players who answer correctly the previous riddle
o Step 3 to N – repeat step 2 until no one manages to answer correctly the riddle 
or until a maximum of 5 riddles were presented (the player who answers faster is 
the winner)

 The server has to count the time a player needs to answer a riddle
 If one player submit a wrong answer he/she must be notified that he/she loosed the 
game and receive the correct answer
 If a player loses while other players are still in the game he can opt to leave the game or 
to stay and be a spectator for the rest of the game, that means:
o seeing the following riddles and the respective players’ answers and correct 
answer
 If a player wins he has to receive the message “Congratulations, you are the winner”
 At the end of the game, the server has to send to all the group’s players, who are still in 
the game (as winners, losers or spectators) the final result
o For each player the following information must be presented:
 Name
 Associated amount of correct answers
 The time needed to answer the last question (if 1 or more players manage to 
answer correctly to the last question)
o The winner must be printed in the first place, with the word “Winner”

2.4 Notes
 It should be noted that there may be several groups simultaneously playing their own 
game, which the server will have to manage concurrently.

2.5 Client
The client must provide an interface that supports the functionalities previously described. It is 
not required that the client provides graphical user interfaces (windows, menus, buttons, etc.);
a command-line interface is sufficient (you will not get extra points for a pretty graphical user 
interface so focus on the essential). The client must be written in Java and interact with the 
server via TCP Sockets.

2.6 Server
The server must be written in Java and use Threads and TCP Sockets. Each thread cannot hold 
more than one socket. The information related to the functionalities, communication, and user 
inputs must be recorded in the memory. 

