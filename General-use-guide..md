This is a brief intro for server owners as well as players on the use of this plugin. If you have any questions, concerns or anything else concerning this plugin please contact me:
Email: Ukraine1449@gmail.com 
Discord: Ukraine1449
Free MySQL database I use: https://www.clever-cloud.com/
Create an issue: https://github.com/Ukraine1449/Kronteq/issues

**Server owners and operators:**
First of all when installing this plugin you will need a MySQL database. This is required to store player stats. There are some available for free so I recommend using one of these. To use this, place it in your plugins folder, restart your server, input the name, password, username and IP of the database and restart your server again. The plugin is now fully operational. The current commands are in the players section. In the future I might add admin commands. If you want something added to the plugin please create an Issue at the link above with your request. The last part is permissions. It is not currently completed so it will be filled out as soon as permissions are added and I remember. 
**Permissions:**

SUMO.debug (for the debuging command. just outputs all major variables in main class)

SUMO.duel (send/accept/deny a duel request)

SUMO.leavequeue (leave the queue of the sumo battles0

SUMO.getQueue (displays the current queue of the sumo arena

SUMO.joinQueue (join the queue of the sumo arena)

SUMO.stats (show your own or another players stats)


**Players:**
These are the general commands that can be used and their use syntax. 
_/stats _
_/stats (Another player)_
This command can be used by itself, or if you want to check the stats of another player, you can put their name there if they are online. 

_/joinqueue_
A command to join the queue to fight someone in the sumo arena. 

_/getqueue_
A command to get the current queue and to see who is currently in it. 

_/leavequeue_
A command to leave the queue if you don't want to continue waiting for a fight. 

_/duel (another player) s_
This is used to ask another player to duel you, the S specifies that you are sending a request to duel

_/duel (another player) a_
This is used when you want to accept a duel from a player if that player has asked you to duel them. The A specifies that this is an acceptance of a duel request.

_/duel (another player) d_
This is used when you want to decline a duel request from another player. The D specifies the declining of the request. 