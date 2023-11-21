Welcome to the ScrimBot1.1 wiki!

## Overview 
This is a file that contains what features the bot currently has. This project has been developed on by Grumpylama and AllSauce alongside our university studies. The project is a Discord bot that allows users of gaming communities to create and manage E-sports team of all levels! It also includes an 
intelligent matchmaking system that allows team managers to search for matches at a set time with ease. 

The bot is still under development and probably won't be running but free to join our discord server for updates and the ability to try the bot
https://discord.gg/t4BNwCdPyU



While this is a little overview I recommend taking a look at the code yourself to gain a better understanding! Happy reading!


## Features

### Ability for users to create and manage teams for games such as Overwatch through the Interface of a Discord Bot

This includes the ability to create teams, join teams, add people to teams, manage trust levels within teams, delete teams, Transfer team ownership 
   and leave teams

### Dynamic matchmaking system 

A matchmaking system allowing teams to matchmake and pair up against each other that considers multiple factors such as the MMR of the teams, time till desired time, team prefrences and match history. The system works by establishing a set number of configurable rules that each team pairing must adhere to. If a pairing doesn't adhere to these rule they cannot be matched. Rules include such as they cannot be too far from eachother in skill rating. They cannot have played recently and they cannot have avoided eachother. These rules get proggresively more relaxed as the play time approaches as it gets more and more important to find a match and less and less important to actually have a scrim to play at the desired time. This is also configurable.

### Seamless intergration with DSharpPlus

The project uses DSharpPlus framework for integration with discord. The project extends DSharpPlus's classes in order to add functionality more specific to our use case. See Classes/DiscordUserExtensions.cs
 

### Spam-proof team joining, 

   With discord IDs being public it is not a good way of adding people to teams. Famous people would be unable to use the system as they would constantly 
   get spammed by our bot to join a team. Therefore we generate a unique hash for each time someone wants to join a team in order to prevent spam.


### Developed with SOLID principles in mind

While the project doesn't perfectly follow the SOLID-principles they have been used extensively.

### Extensive logging using Serilog

In order to ease troubleshooting during both development and deployment the entire project is developed with logging and in mind

### You can host it yourself!

In order to host it you will need to use your own discord bot and therefore your own data. Just create a discord bot in the discord developer portal and use the discord bot token when promted by the program. You will also need to create a Folder named "Data" in the directory where you are running the application.







