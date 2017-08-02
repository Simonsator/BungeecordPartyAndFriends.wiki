## Add Clans as a dependency for your plugin
Add this line into your plugin.yml: depends: [Clans]

## Add SubCommands
For clan subcommands there is the abstract class ClanSubCommand. You can find it inside the package de.simonsator.partyandfriends.clan.api. Your own command needs to extend this class. The JavaDoc explains how to use the class. You need to register the generated object by ClanManager.getInstance().getClanCommands().addCommand(pCommand: ClanSubCommand)

## Add clan stats 
You can add stats of your minigame to Clans. They will get called when someone uses the command /clan stats. A stat is represented by the class ClanStat. Your stat needs to implement that class. Then you need to register the stat by the following line of code: ((Stats) de.simonsator.partyandfriends.clan.commands.ClanCommands.getInstance().getSubCommand(Stats.class)).registerClanStats(ClanStat pStats, Plugin pPlugin);
