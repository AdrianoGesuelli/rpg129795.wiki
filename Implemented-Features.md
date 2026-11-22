# 🎮 Implemented Features
 
## 🏠 Main Menu
 
From the main menu the player can:
 
- **New Game**: start a new run;
- **Continue**: resume the saved run (disabled if there is no save);
- **How to Play**: open the in-game tutorial, which explains actions, damage types and affinities, classes, relics and enemy behaviour;
- **Quit**: close the game.
---
 
## 🧍 Character Creation
 
The player controls a **single character**. At the start of every run they choose:
 
- **Name**;
- **Class**: defines the base stats (HP, Defense, Evasion, Critical chance) and the starting weapon;
- **Subclass**: modifies the class stats and may grant an extra combat action;
- **Relic**: a passive power that is always active and never needs to be used. Any class and subclass can carry any relic.
---
 
## 🏰 Castle Exploration
 
- The player chooses one of the **3 entrances** to the castle. Each entrance is guarded by a **fixed enemy**.
- After the entrance, the castle is explored **floor by floor**.
- On each floor the player faces an enemy drawn at random from a **pool of enemies**.
- In the current release the castle has **one floor** after the entrance.
---
 
## ⚔️ Turn-Based Combat
 
Combat is turn-based and **the player always acts first**.
 
### Player actions
 
| Action | Effect |
|---|---|
| **Attack** | Strike with the equipped weapon. |
| **Subclass ability** | Extra action granted by some subclasses. |
| **Defend** | Until the next turn you cannot dodge, but every blow hurts less and you may block statuses. |
| **Dodge** | Until the next turn you are much harder to hit, but a blow that lands hurts more. |
| **Observe** | Gives the player a clue on the enemy's affinities. Usable once per fight; the enemy still acts during that turn. |
 
Defend and Dodge are **stances** that last one turn: at the start of the player's next turn the character returns to a neutral stance.
 
### Attack resolution
 
Every attack, by the player or by an enemy, rolls a **d100**:
 
- a roll above *(100 − Critical chance)* is a **critical hit** and deals double damage;
- otherwise, a roll equal to or below the target's **Evasion** is a **miss**;
- anything else is a **normal hit**.
If the attack lands, damage is rolled within the weapon's damage range, so every blow is different. Damage is then calculated in this order: **rolled damage → stance → affinity → Defense**.
 
---
 
## 🔥 Damage Types and Affinities
 
**Damage types:** Physical, Magic, Fire, Water, Wind, Earth, Holy, Dark, Poison and Necrosis.
 
Every creature has an **affinity** with each damage type, which determines how much damage it takes:
 
- a percentage of the damage (weakness or resistance);
- **immunity**: no damage, and the related status cannot be applied;
- **absorption**: the attack heals the target instead of hurting it.
Enemy affinities are **hidden**: the player discovers them by trying different attacks or by using *Observe*.
 
---
 
## ☠️ Status Effects
 
| Status | Type | Effect |
|---|---|---|
| **Poison** | Damage over time | Hurts at the start of the victim's turn for 3 turns. Each new application adds a stack and makes it stronger. Ignores Defense. |
| **Necrosis** | Damage over time | Hurts at the end of the victim's turn for 3 turns. Ignores Defense. |
| **Vulnerable** | Debuff | +50% damage taken for 5 turns. |
| **Weakened** | Debuff | −50% damage dealt with attacks for 5 turns. |
 
---
 
## 👹 Enemy Behaviour
 
- **Action pool**: every enemy has its own pool of actions and draws one at random each turn. Each action has a **weight**: an action with weight 4 is chosen four times as often as one with weight 1.
- **Analyze**: every enemy can spend a turn analysing the player. Its next attack has +50% critical chance and +50% damage. An enemy never analyses twice in a row.
- **Curse of the Demon Lord**: every enemy can call upon the Demon Lord, and the curse strikes on its next turn. It takes 25% of the player's maximum HP ignoring Defense and, if it hits, also inflicts Necrosis, Vulnerable and Weakened.
  - *Defend*: the player takes 70% of the damage and none of the effects.
  - *Dodge*: if the curse misses nothing happens; if it hits, it hurts even more.
---
 
## 🗡️ Equipment
 
Equipment is entirely **passive**: the weapon comes from the chosen class and the relic is always active. For now, there is no inventory to manage during the run.
 
---
 
## 💾 Saving and Loading
 
- The game can be saved to file **only after a victorious fight**: the player is asked whether to save before moving to the next floor.
- A saved run can be resumed from the main menu with **Continue**.
- During a fight the player can return to the main menu after a confirmation; any progress since the last save is lost.
---
 
## 🏁 End of the Run
 
A run ends in one of two ways:
 
- **Game over**, when the character's HP reaches 0;
- **Victory**, when the last floor is cleared. In the current release this means defeating the entrance enemy and the enemy of floor 1.
 