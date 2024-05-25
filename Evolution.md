# Vampire Lord

## Description :

Vampires can evolve into Vampire Lords after drinking the blood that the Ender Dragon drops on death.
Beware that the evolution process will incapacitate you for a brief amount of time.



## Technical details : 

[data/origins_vampire/powers/blood/drink/ender_dragon.json](https://github.com/Venekiel/Origins-Vampire/blob/latest/data/origins_vampire/powers/blood/drink/ender_dragon.json) defines what happens when you drink the blood of the Ender Dragon.

In short, the timed effect [data/origins_vampire/powers/evolve/vampire_lord.json](https://github.com/Venekiel/Origins-Vampire/blob/latest/data/origins_vampire/powers/evolve/vampire_lord.json) is applied to the evolving Vampire. When this effect ends, it changes the origin of the player from Vampire to Vampire Lord using an Origins command, then it revokes itself.

### Ender Dragon's blood
[Ender Dragon loot table](https://github.com/Venekiel/Origins-Vampire/blob/latest/data/minecraft/loot_tables/entities/ender_dragon.json)

A function exists to give yourself the Ender Dragon blood :
```
/function origins_vampire:give/ender_dragon/blood
```