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