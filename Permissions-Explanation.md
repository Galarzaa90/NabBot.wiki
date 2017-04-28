When the bot is first added to a server, a role is created with the permissions defined in the invite link. To operate correctly, the bot needs the following permitions.

## Read Messages
This permission is needed for obvious reasons. If the bot can't read messages, it can't respond to commands. If this permission is not set for a channel, the bot won't even appear on the online list on that channel. This permission can be denied for specific channel if you don't want it to be on that channel. If this permission is denied, all other permissions are considered denied automatically.

## Send Messages
An obligatory permission. The bot needs this to be able to respond to commands and make announcements.

## Read Message History

## Add Reactions

## Manage Messages
This permission is needed in order for [command pagination](https://github.com/Galarzaa90/NabBot/wiki/Commands#paginator) and ask channel functionality to work correctly. This permission allows the bot to remove your reactions from paginating replies so you can press the reaction button again.

In the case of ask channels, this is needed in order to let the bot remove messages that are not commands.

## Embed Link
Many commands feature Discord embeds. These are rich format replies that allow the use of masked links, thumbnails, timestamps, fields, etc. Denying this permission makes such commands stop working.

## Attach Files
Some commands like /item, /monster and /house display a related image. This permission allows the bot to attach the image as part of the message. Disabling this permission won't break those commands functionality but images won't be shown anymore.

## Mention Everyone
This permission is not required directly, but is left to have the possibility to have global announcements.