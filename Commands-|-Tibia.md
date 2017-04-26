# Tibia commands
## /whois [*playerName/discordUser*]
*Other aliases: /check, /player, /checkplayer, /char, /character*

This commands has 2 functions:
* It retrieves and displays info about a Tibia character
* It retrieves the list of characters linked to a discord user

If the parameter matches a discord user, it displays a list of the characters linked to that user. If the parameter matches a character, it will display the character's info, such as level, vocation, guild, world, etc.

If the character found is registered to a discord user, it will show the owner of the character.

Both cases can match simultaneously.

It also shows the character's corresponding highscore positions, however, this is only available for registered characters.

#### Examples:
**/whois Galarzaa Fidera**

![image](https://cloud.githubusercontent.com/assets/12865379/25361922/c9350c2e-2905-11e7-961b-0773c5f8ac61.png)

In this case, it matched *Galarzaa Fidera* to a character, and that character is registered to user @Galarzaa

**/whois Galarzaa**

![image](https://cloud.githubusercontent.com/assets/12865379/25361940/e38ee77a-2905-11e7-810a-1e0060681fc5.png)

In this case, Galarzaa matches the discord user @Galarzaa, so a list of his registered characters is displayed. However, it also matches the character *Galarzaa* which may not be necessarily related to the user.

---

## /guild *guildname*
*Other aliases: /guildcheck, /checkguild*

Shows who's currently online in a guild. It also shows if the guild owns a guildhouse.

#### Example:
/guild Redd Alliance

![image](https://cloud.githubusercontent.com/assets/12865379/25362039/67f733e6-2906-11e7-9977-ce6ec14df5e8.png)

---

## /share *level/player*
*Other aliases: /expshare, /party*

Shows the party experience share for a determined level. If a name is used as parameter, it retrieves the player's level and it uses that for the calculation.

#### Example:
/share 300  
![image](https://cloud.githubusercontent.com/assets/12865379/25453759/042b2ee2-2a7f-11e7-8cdc-04677b62af42.png)

/share Galarzaa Fidera  
![image](https://cloud.githubusercontent.com/assets/12865379/25453790/19b6d982-2a7f-11e7-9180-dc8ecbee00e9.png)

---

## /itemprice *name*
*Other aliases: /checkprice, /item*

Shows the in-game look text of an item, a list of NPCs taht buy and/or sell it (only the best price is considered) and list of monsters that drop it with their approximate chance percentages. The embedded message's sidebar color shows if a major loot NPC buys it can be noticed at quick glance. Yellow for Rashid, Blue and Green for Djinns, and Purple for gems. When listing Rashid, it will show the city Rashid's currently in.

The answer given may be shortened to avoid spam in chats. For longer replies, the command must be used in the ask channel or via private message.

#### Example:
/item dragon scale mail  
![image](https://cloud.githubusercontent.com/assets/12865379/25454236/9ac8d5d8-2a80-11e7-8e2e-372e8cbe6e57.png)

**When used on the ask-channel or private message**  
/item dragon scale mail  
![image](https://cloud.githubusercontent.com/assets/12865379/25454012/eaad2910-2a7f-11e7-82f2-3968a2b51f71.png)

---

## /deaths [*player*]
*Other aliases: /deathlist, /death*

If a player is specified, it displays a list of that player's recent deaths. If no player is specified, it will show the recent deaths of all players registered in the database. The number of entries shown per page is higher in ask channel and private channels.

#### Example:
/deaths Dozzle  
![image](https://cloud.githubusercontent.com/assets/12865379/25454591/daf3047a-2a81-11e7-97c7-c8c160fc2b9d.png)

/deaths  
![image](https://cloud.githubusercontent.com/assets/12865379/25454641/12eeba9a-2a82-11e7-8338-6a58d923b6c5.png)

### Subcommand: /deaths monster [*name*]
*Other aliases: /deaths mob, /deaths killer*

Shows recent deaths by a specific monster or killer.

#### Example:
/deaths mob Lloyd  
![image](https://cloud.githubusercontent.com/assets/12865379/25454867/b690f1fe-2a82-11e7-8273-3d3aff9bbd16.png)

### Subcommand: /deaths user [*name*]

Shows recent deaths by all characters registered to a user.

#### Example:
/deaths user Dozzle  
![image](https://cloud.githubusercontent.com/assets/12865379/25455263/fd89616c-2a83-11e7-8aee-510e74a4f9d8.png)

---

## /levels [*player*]
*Other aliases: /levelups, /lvl, /level, /lvls*

If a player is specified, it displays a list of the player's recent level ups. If no player is specified, it will show the recent level ups of all players registered in the database.

#### Example:
>/levels Galarzaa Fidera  
>**Galarzaa Fidera** latest level ups:  
>    Level **194** - *23 hours ago*  
>    Level **193** - *6 days ago*  
>    Level **192** - *8 days ago*  
>    Level **191** - *8 days ago*  

>/levels  
>Latest level ups:  
>    Level **69** - Travok Helljaw (**@pfoote**) - *2 hours ago*  
>    Level **35** - Wild Majinbuzz (**@MajinBuzz**) - *3 hours ago*  
>    Level **149** - Repimboca da Parafuzeta (**@Bicho Doente**) - *3 hours ago*  
>    Level **224** - Gixys (**@Gixys**) - 4 hours ago  
>    Level **228** - Perplexed Penguin (**@Penguin**) - *4 hours ago*  

---

## /stats [*level,vocation*]/[*charactername*]

Replies with the hitpoints, mana and capacity of a character with that level and vocation, or if a character's name was entered, it replies with it's stats.

#### Example
>/stats 50,ek  
>A level 50 knight has:  
>    815 HP  
>    300 MP  
>    1,520 Capacity  
	
>/stats Galarzaa Fidera  
> Galarzaa Fidera is a level 213 royal paladin, he has:  
>    2,235 HP  
>    3,165 MP  
>    4,570 Capacity  

>/stats mage,400  
A level 400 mage has:  
    2,145 HP  
    11,850 MP  
    4,390 Capacity  

---

## /blessings *level*
*Other aliases: /bless*

Replies with the cost of blessings for that level. For players over level 100, it will also display the cost of the Blessing of the Inquisition.

#### Example:
>/bless 110  
>At that level, you will pay **18,000** gold coins per blessing for a total of **90,000** gold coins.  
>Blessing of the Inquisition costs **99,000** gold coins.  

>/bless 90  
>At that level, you will pay 14,000 gold coins per blessing for a total of 70,000 gold coins.  

---

## /spell *name/words*

Replies with information on a certain spell.

---

## /time
*Other aliases: /serversave, /ss*

Displays the time in CipSoft's (CET/CEST), Brazil's and Mexico's timezones, the time until server save and Rashid's current city.

### Example:
>/time  
>It's currently **02:24** in Tibia's servers.  
>**21:24** in Brazil (Brasilia).  
>**17:24** in Mexico (Sonora).  
>Server save is in 7 hours and 35 minutes.  
>Rashid is in **Ankrahmun** today.