The base commands for carmor are: `/ca`, and `/carmor`. 

---
### Base / Gui Command
**`/ca`**, **`/ca`**<br>
**Permission**: carmor.gui<br>
Will open the Carmor gui for the player who issued the command. From this Gui they will be able to buy the armor pieces.

---

### List Command
**`/ca l`**, **`/ca list`**<br>
**Permission**: carmor.list<br>
List the armor sets that are currently registered with the server.

---

### Help Command
**`/ca h`**, **`/ca help`**<br>
**Permission**: carmor.help<br>
Will send the player who issued the command the help message from the messages.yml.

---

### Reload Command
**`/ca r`**, **`/ca reload`**<br>
**Permission**: carmor.reload<br>
Will reload all of the configuration files for the plugin.

---

### Give Command
**`/ca g`**, **`/ca give`**<br>
**Permission**: carmor.give<br>
This command is used to give a player a piece of armor without having to open the gui.<br>
**Arguments**:<br>
**`/ca g <player> <set number> <armor piece> <amount>`**
* `<player>`: String, the player who will receive this piece of armor
* `<set number>`: Integer, the number of the armor set in the armor.yml file. E.g. 1 will refer to the armor-set-1 configuration from the armor.yml
* `<armor piece>`: String, the actual item that will be given to the player, this must be a valid Minecraft item. E.g. diamond_helmet.
* `<amount>`: Integer, the amount of the given item that will be given to the player, default it 1.

---