# Tibia commands
## /whois [*playerName/discordUser*]
*Other aliases: /check, /player, /checkplayer, /char, /character*

This commands has 2 functions:
* It retrieves and displays info about a Tibia character
* It retrieves the list of characters linked to a discord user

If the parameter matches a discord user, it displays a list of the characters linked to that user. If the parameter matches a character, it will display the character's info, such as level, vocation, guild, world, etc.

If the character found is registered to a discord user, it will show the owner of the character.

Both cases can match simultaneously.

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

Shows who's currently online in a guild.

#### Example:
/guild Redd Alliance

![image](https://cloud.githubusercontent.com/assets/12865379/25362039/67f733e6-2906-11e7-9977-ce6ec14df5e8.png)

---

## /share *level/player*
*Other aliases: /expshare, /party*

Shows the party experience share for a determined level. If a name is used as parameter, it retrieves the player's level and it uses that for the calculation.

#### Example:
>/share 134  
>A level 197 can share experience with levels **131** to **295**.

>/share Galarzaa Fidera<br>
>**Galarzaa Fidera** (194) can share experience with levels **129** to **291**.

---

## /itemprice *name*
*Other aliases: /checkprice, /item*

Shows the in-game look text of the item and a list of NPCs that buy and/or sell the item (only the best price is considered). If the list is too long and the command is on a server chat, it will reply with a summary of the npcs and send a private message to the user with the full list. If the command is used on a private message, the bot will always give the full list. When listing Rashid, it will display the current city he's in.

#### Example:
>/item scarab shield  
>You see a scarab shield (Def:25). It weighs 47.00 oz.  
>**Scarab Shield** can't be bought from NPCs.  
>**Scarab Shield** can be sold for 2,000 gold coins to:  
>**Rashid** in *Liberty Bay*  

>/item spike sword  
>You see a spike sword (Atk:24, Def:21 +2). It weighs 50.00 oz. It can be enchanted with an element.  
>**Spike Sword** can be bought for 8,000 gold coins from:  
>    Flint in Rathleton  
>    Morpel in Yalahar  
>    Ulrik in Thais  
>    *And 18 others.*  
>**Spike Sword** can be sold for 1,000 gold coins to:  
>    Nah'Bob in Blue Djinn's Fortress  
>The list of NPCs was too long, so I PM'd you an extended version.

---

## /deaths [*player*]
*Other aliases: /deathlist, /death*

If a player is specified, it displays a list of that player's recent deaths. If no player is specified, it will show the recent deaths of all players registered in the database.

#### Example:
>/deaths Galarzaa Fidera  
>Galarzaa Fidera recent deaths:  
>    Died at level *193* by a lizard high guard - *2 days ago*  

>/deaths  
>Latest deaths:  
>    Aeon on Fidera (**@Aeon**) - Died at level **117** by a vile grandmaster - *5 minutes ago*  
>    Adollo The Sorc (**@AdolloBAXWARsago**) - Died at level **74** by a hero - *22 hours ago*  
>    Joey Bandalo (**@joeybandalo**) - Died at level **161** by a hero - *1 day ago*  
>    Donna Marocas (**@Pepyto**) - Died at level **64** by an ice golem - *1 day ago*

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