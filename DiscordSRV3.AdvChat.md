# DiscordSRV3.AdvChat - A Discord plugin that sends messages from in-game to Discord!
## Welcome
DiscordSRV3.AdvChat is a plugin that sends chat from in-game to Discord. Without the hassle of having it being cycled as in-game > IRC > Discord! Since the plugin is still really new, so please send all the errors to me on Discord at SpicyCombo#1665 so I can fix them.
I actually have some unique features :D and somethings on to do list of course.

✔ Playing with ? players status
✔ Embed `.who` command
✔ Player names in bold
✔ Console Chat
✔ Player joining a game mode message
✔ Player AFK and un-AFK message
✔ Plugin startup / shutdown message
✔ Character replacing "i.e. if you have a in-game character indicated as a emote or something"
❌ Player names and ranks in .who
❌ IRC chat messages

## Setup
In order to setup the plugin, you need to download DiscordSRV3.AdvChat.cs and then put the file in the "plugins" folder at where MCGalaxy lives. Then, you will need to configure the followed lines below:

**line 31** - Configure plugin startup message when connected to Discord.

**line 32** 

**line 182** - Configure your Guild ID, Text Channel ID, example should be like `_client.GetGuild(1234567890).GetTextChannel(1234567890).SendMessageAsync(socketmessage);`

**line 188** - Configure your bot's token. Get your bot token from https://discord.com/developers

**line 207** - Configure the channel where you want your bot to listen to the .who command.

**anywhere below line 266 and line 341** - Configure characters from in-game and replace it with an custom character / emote

Then, download everything from the uploads/Discord.Net folder, then put them at where MCGalaxy lives.

Now, after you have finished all the steps, type command `/plugin compile DiscordSRV3.AdvChat` and `/plugin load DiscordSRV3.AdvChat`, the server would crash but don't worry! And after the server restarts, type command `/plugin load DiscordSRV3.AdvChat` and then your bot should be online at ready to go!