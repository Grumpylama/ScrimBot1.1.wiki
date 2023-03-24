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

A matchmaking system allowing teams to matchmake and pair up against each other that considers multiple factors such as the MMR of the teams, time till desired time, team prefrences and match history. In the future we will have an Elo-system allowing making team managers jobs a lot easier.

### Seamless intergration with DSharpPlus

The project uses DSharpPlus framework for integration with discord. The project extends DSharpPlus's classes in order to add functionality more specific to our use case. See Classes/DiscordUserExtensions.cs

### Intelligent saving system

Saving system that allows both for encrypted saving and that allows for unencrypted saving. 

### Asynchronous programming

By using asynchronous programming the bot is able to simultaneously have multiple conversations and handle matchmaking with a lot of teams. 

### Spam-proof team joining, 

   With discord IDs being public it is not a good way of adding people to teams. Famous people would be unable to use the system as they would constantly 
   get spammed by our bot to join a team. Therefore we generate a unique hash for each time someone wants to join a team in order to prevent spam.

### Secure data management

The bot encrypts both the discord API-token and its data using AES. This is actually the only reason we can have this repo public since otherwise our bot token would be publicly available. The data in the repo is not our actual data but instead example data


### Developed with SOLID principles in mind

While the project doesn't perfectly follow the SOLID-principles they have been used extensively.

### Extensive logging using Serilog

In order to ease troubleshooting during both development and deployment the entire project is developed with logging and in mind







