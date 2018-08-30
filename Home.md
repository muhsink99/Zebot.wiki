# Welcome to the Zebot wiki!

Zebot is a Discord bot designed to handle various tasks. These primarily include: 
* Music streaming 
* OPGG stats [EUW only, will expand on later on] 
* Displaying user information (name, date of creation, etc...) 
* As well as a bunch of random stuff like rolling a random number between 1 and 999. 

## **Commands:** 
### Music streaming commands: 
* {prefix}play <youtube-url> : If a bot is not currently in a voice channel, join the user's voice channel and begin to play the song. If it's already in a voice channel, queue the song instead. 
* {prefix}queue : Display the list of currently queued songs. 
* {prefix}skip (60 second cooldown) : Vote to skip a song. 3 votes are required to skip a song. 
* {prefix}veto : skip a song. The "Music Bot" role is required to execute this command. 
* {prefix}leave : Leave the voice channel, thus emptying the song queue. 

### Misc: 
* {prefix}github : Provides a link to this github repository. 
* {prefix}ping : Pong! 
* {prefix}userinfo <discord-mention> : Returns information about the discord user's information 
* {prefix}random : Roll a random number between 1 and 999!
* {prefix}opgg <summoner-name>: Return a link of the user's OPGG [EUW only]. 
