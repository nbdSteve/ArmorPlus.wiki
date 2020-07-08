Armor+ configurable files that will alter how the plugin appears in-game to players. Each file will be generated or loaded when the plugin starts up, if the file is being generated a message is sent to the console logging this. Otherwise the plugin will load your custom configuration.

---

### Default configuration file list:
* **[armor+.yml](https://github.com/nbdSteve/ArmorPlus/wiki/Config)**
* **[permissions.yml](https://github.com/nbdSteve/ArmorPlus/wiki/Permissions)**
* **[lang/debug.yml](https://github.com/nbdSteve/ArmorPlus/wiki/Debug)**
* **[lang/messages.yml](https://github.com/nbdSteve/ArmorPlus/wiki/Messages)**
* **[assets/blocked.yml](https://github.com/nbdSteve/ArmorPlus/wiki/Blocked)**
* **[sets/alchemist.yml](https://github.com/nbdSteve/ArmorPlus/wiki/Alchesmist)**
* **[sets/developer.yml](https://github.com/nbdSteve/ArmorPlus/wiki/Developer)**
* **[sets/feast.yml](https://github.com/nbdSteve/ArmorPlus/wiki/Feast)**
* **[sets/feather.yml](https://github.com/nbdSteve/ArmorPlus/wiki/Feather)**
* **[sets/phantom.yml](https://github.com/nbdSteve/ArmorPlus/wiki/Phantom)**
* **[sets/ranger.yml](https://github.com/nbdSteve/ArmorPlus/wiki/Ranger)**
* **[sets/shift.yml](https://github.com/nbdSteve/ArmorPlus/wiki/Shift)**
* **[sets/traveller.yml](https://github.com/nbdSteve/ArmorPlus/wiki/Traveller)**
* **[sets/yeti.yml](https://github.com/nbdSteve/ArmorPlus/wiki/Yeti)**
* **[sets/yijiki.yml](https://github.com/nbdSteve/ArmorPlus/wiki/Yijiki)**

---

### Tutorials:
* **[How to create a custom set]**
* **[How to add custom set data]**
* **[How to add permanent potion effects to an armor set]**

---

### Permament Potion Effects
How to add Permament Potion Effect to armor set:

 1. Open your set file named for example: fairy.yml. It can be found in sets folder.
 2. Scroll down a bit or (using notepad++ for example) press CTRL+F to search for ```set-data```.
 
Code will look like this:

```yaml
   1:
    type: basic
    damage-increase: -1
    damage-reduction: -1
    health: -1
    kb: -1
```

 3. Add this after ```kb:```.
 
```yaml
    status-effects:
      speed:
        duration: 999999
        level: 1
```

Code will look like this:

```yaml
    type: basic
    damage-increase: -1
    damage-reduction: -1
    health: -1
    kb: -1
    status-effects:
      speed:
        duration: 999999
        level: 1
      regeneration: # You can add more effects as well
        duration: 999999
        level: 1
```

---