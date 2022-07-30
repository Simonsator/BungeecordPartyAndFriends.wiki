# This wiki entry is only for the Bungeecord/Velocity version. For the Spigot version please refer to the "How To Set-Up​" section from the [plugin page](https://www.spigotmc.org/resources/party-and-friends-extended-for-spigot-supports-1-7-1-19.11633/)
## Which minigames are supported?
In general all minigames are supported, which either offer a bungee/proxy mode in their config (no additional setup in Party and Friends required), or which can be started using a command (the command has to be entered into the config.yml under "Party.MiniGameStartingCommands.Commands").
## Is Bedwars1058 supported?
This depends on how you setup Bedwars1058. Their are multiple different proxy modes you can choose from in the bedwars1058 config:
* Modern Bungee, which is totally broken, but can be fixed by using the party and friends integration which requires the [Party API for Spigot](https://www.spigotmc.org/resources/spigot-friend-api-for-party-and-friends-for-bungeecord.12597/) (requires 
Redis (for further information refer to the installation section of the [Party API](https://www.spigotmc.org/resources/spigot-friend-api-for-party-and-friends-for-bungeecord.12597/)) and therefor the [Extended Edition of Party and Friends](https://www.spigotmc.org/resources/party-and-friends-extended-edition-for-bungeecord-velocity-supports-1-7-1-19.10123/))
* Legacy Bungee (this will work out of the box)
* Multi arena, which works using Party and Friends config option "MiniGameStartingCommands".