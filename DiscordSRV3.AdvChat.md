# DiscordSRV3.AdvChat - A Discord plugin that sends messages from in-game to Discord!
## Thanks to all these people that have helped along the way
UnknownShadow200, Revenor

## Welcome
DiscordSRV3.AdvChat is a plugin that sends chat from in-game to Discord. Without the hassle of having it being cycled as in-game > IRC > Discord! Since the plugin is still really new, so please send all the errors to me on Discord at SpicyCombo#1665 so I can fix them.
I actually have some unique features :D and somethings on to do list of course.
##
![Example](https://raw.githubusercontent.com/SpicyCombo/MCGalaxy-Things/main/uploads/content/discordsrvexample.png)

## Features
* ✔ Playing with ? players status
* ✔ Embed `.who` command
* ✔ Player names in bold
* ✔ Console Chat
* ✔ Player joining a game mode message
* ✔ Player AFK and un-AFK message
* ✔ Plugin startup / shutdown message
* ✔ Character replacing "i.e. if you have a in-game character indicated as a emote or something"
* ❌ Player names and ranks in .who
* ❌ IRC chat messages

## Setup
### Mono runtime, Linux
In order to setup the plugin, you need to download DiscordSRV3.AdvChat.cs and then put the file in the "plugins" folder at where MCGalaxy lives. Then, you will need to configure the followed lines below:

**line 48** - Configure plugin shutdow message when connected to Discord.

**line 187** - Configure which channel in-game chat message should be sent to, and your guild ID

**line 182** - Configure where your startup / shutdown message should be sent to.

**line 200** - Configure your bot's token. Get your bot token from https://discord.com/developers

**line 204** - Configure your bot's status

**line 220** - Configure the channel where you want your bot to listen for the .who command

**line 228** - Configure the prefix's color.

**line 229** - Configure the prefix that's shown every time when someone sends a message from Discord

**line 230** - The default color of the Discord user. Configure the color of the Discord user using `custom$s.txt`, for more ask UnknownShadow200.

**line 408** - Place to configure the updated status.

Then, download everything from the uploads/Discord.Net folder, then put them at where MCGalaxy lives.

Now, after you have finished all the steps, type command `/plugin compile DiscordSRV3.AdvChat` and `/plugin load DiscordSRV3.AdvChat`, the server would crash but don't worry! And after the server restarts, type command `/plugin load DiscordSRV3.AdvChat` and then your bot should be online at ready to go!
### Windows
You'll need to download and configure DiscordSRV3.AdvChatWindows.cs instead, and configure the same fields listed above.