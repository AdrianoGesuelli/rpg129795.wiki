# 🔄 Extensibility Mechanisms
 
## 🧩 How to add new content
 
| To add… | How |
|---|---|
| **An enemy** | Create an `EnemyTemplate` in an `enemyList` class with its `EnemyTier`: it automatically joins the pool of that floor. |
| **A floor** | Create a new enemy list (e.g. `Floor2Enemies`), add it to `EnemyBestiary`, map it in `GameFlow` and raise `lastAvailableFloor`. `EnemyTier` already includes `FLOOR_2`, `FLOOR_3` and `BOSS`. |
| **An enemy action** | Add an `EnemyAction` with its weight to the enemy's template. |
| **An enemy behaviour** | Implement `EnemyBehavior` and pass it in `EnemyFactory`. |
| **A player action** | Implement `CombatAction`. To give it a cooldown, wrap it in `CooldownAction`. |
| **A class** | Add a `CharacterClass` with its starting weapon to `ClassCatalog`. |
| **A subclass** | Add a `Subclass` to `ClassCatalog`; for an extra action, implement `SubclassWeaponAbility`. |
| **A relic** | Implement `Relic`, overriding only the effects it changes, and add it to `RelicCatalog`. |
| **A weapon** | Add a `WeaponTemplate`, or implement `Weapon`. |
| **A status effect** | Extend `DoTEffect` or `TimedEffect` and add it to `StatusType`. |
| **A damage type** | Add it to `DamageType`: enemies without a specific affinity treat it as `NORMAL`. |
| **A new item category** | Implement `Item`. |
 
---
 
## 🔮 Future integrations
 
| Integration | Mechanism |
|---|---|
| Additional enemy actions | New `EnemyAction` in the templates; new kinds of action in `EnemyActionType` |
| Spells (*Ancient Skull*) | New `CombatAction` using the existing `MAGIC` damage type, granted by a new `Item` |
| Endings | New end conditions in `GameFlow`, using the `BOSS` tier |
| Permadeath | Delete the save on defeat |
| Passive actions | New hooks with neutral defaults, like the ones in `Relic` and `StatusEffect` |
| Narrator | New messages in `CombatMessages` (the log already has a narrator style) |
| New weapons from loot or exploration | New `Weapon` implementations and a loot list in `EnemyTemplate` |
| Weapon requirements | A requirement check on `Weapon`, verified when equipping |
| New enemies | New enemy lists and `CombatAction` |
| NPCs and quests | New screens and a dedicated package |
| New classes and subclasses (*Sorcerer*, *Barbarian*) | New entries in `ClassCatalog` and new `SubclassWeaponAbility` implementations |
| Improved story | New texts for entrances, floors and narrator |
| Initiative system | Turn order in `CombatSession` based on stats instead of always starting with the player |
| Quality of life updates | Changes to the GUI, independent of the game logic |
 