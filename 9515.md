# R3DVanilla
Plugin aimed at enhancing vanilla experiences.
## Features
* **Enderman Anti-Grief**
  * Stops endermen from stealing your stuff.
* **Private Messages with quick reply**
  * Got something to tell a friend but you're too lazy to go over to discord? Use this beautiful replacement to private messages that Mojang gave us. You can also quickly reply to the last person that messaged you.
  * **/message** \<player\> \<message\>
    * You can also use: _**/msg /m /tell /w**_  
  * **/reply** \<message\>
    * You can also use: _**/r**_
* **In-game notes**
  * A command used to create, replace, and remove notes.
  * **/note** add \<note\>
  * **/note** del \<note number you want to delete | all\>
    * Using the keyword "all" will remove all your notes.
  * **/note** replace \<note number\> \<note\>
  * **/note** last \<note\>
    * Replaces the last note you added.
  * **/note view** or **/notes**
    * View all of your notes.
* **Single Player Sleep**
  * Allows the server to skip the night if only one player is sleeping.
  * Has a cancel feature just in case someone wants the night, this will also notify all sleeping players.
  * Once a sleeping event gets canceled the plugin will switch to a majority "vote". This vote is controlled by how many people are sleeping. There is a custom option in the config to set your own percentage (default: 51).
  * Majority sleeping will also ignore players that are currently AFK
* **Setting Spawn Point**
  * Allows the player to set their spawn point by right-clicking on their bed while it's not night time.
* **Afk**
  * Afk works in two parts. After a certain amount of time thats specified in the config (5 minutes default), the plugin will mark you as afk, once you move, chat, open chests, ect... you will become un-afk.
  * If you are afk fishing you will be marked as afk like normal. 
  * This command will notify everyone that you are now afk.
  * **/afk**
    * Simply type in /afk again to notify that you are back or just type in chat.
* **Portal Calculator**
  * A command to know where to build your portal in the nether or the overworld. If you are in the overworld, stand where you want your portal to be and type in the command, then you will get the exact coordiants to where you need to build your portal in the nether. If you are in the nether, stand where you want your portal to be and type in the command, then you will get the exact coordiants to where you will need to build your portal in the overworld.
  * **/portal**

#### [WIKI updated: 1/26/19 - Plugin version: 1.3]