# 🧠 Identified Responsibilities
 
## 🧍 Character
- Represent the player character and its stats
- Build the character from class, subclass and relic
- Define classes, subclasses and their abilities
## ⚔️ Combat
- Represent a combatant (player or enemy)
- Manage the turns of a fight and its outcome
- Execute the combat actions and their cooldowns
- Represent the stances
- Resolve an attack: hit, miss or critical, and the damage dealt
- Represent damage types and affinities
- Manage status effects (damage over time and debuffs)
## 👹 Enemies
- Represent an enemy and create it from its data
- Group enemies into pools by floor and pick one at random
- Choose the enemy's action (weighted random, Analyze, Curse)
- Reveal the enemy's affinities when observed
## 🗡️ Items
- Provide a common abstraction for items
- Represent weapons and relics
## 🏰 Game Flow
- Represent the castle entrances
- Set up the game
- Manage the progression of a run
## 💾 Persistence
- Represent the data to save
- Save and load the game on file
## 🖥️ Graphical User Interface
- Navigate between screens
- Handle the user input of each screen
- Create the controllers with their dependencies
- Prepare the data and texts shown to the player
 