# 🤖 AI Usage Declaration
 
AI tools were used **as a support**, never as a replacement for personal work. All the code in this repository has been written, understood and tested by me, and all design choices (class responsibilities, interfaces, package structure) are my own.
 
- **Claude was used for:**
  - balancing the game mechanics
  - balancing the game statistics
  - calculating probabilities and working through complex formulas
  - simulating specific scenarios to test possible caps (maximum values) and implementations
  - choosing the colours and style that best fit the game's aesthetic, based on input I provided
---
 
## 📋 Detailed description and purpose
 
| Use | Purpose | Examples in the project | Personal contribution |
|---|---|---|---|
| Balancing the game mechanics | Making every choice meaningful, so that no action, stance or relic is always the best option | Stance modifiers (`Stance`), the Curse of the Demon Lord, the enemy's Analyze, the relic effects | I designed the mechanics. Claude helped evaluate whether they were fair and suggested adjustments, which I then chose and implemented |
| Balancing the game statistics | Keeping fights challenging but winnable, aiming for a win rate of around 60% for every combination of choices made during character creation (class, subclass and relic) | Stats of classes (`ClassCatalog`), weapons (`StartingWeapons`) and enemies (`EntryEnemies`, `Floor1Enemies`) | I set the values and tested them by playing. Claude was used to compare them and spot imbalances |
| Calculating probabilities and complex formulas | Understanding the real effect of the numbers before putting them into the game | The d100 roll for critical hits and misses (`HitResolver`), the order of damage modifiers (`AttackResolver`), weighted action choice (`WeightedRandomBehavior`), poison stacks | I wrote the formulas in the code. Claude helped verify the resulting probabilities and average damage |
| Simulating scenarios to test caps | Finding extreme combinations that could break the game | Evasion reached by combining Dodge with evasion bonuses from subclasses and relics; damage taken while Vulnerable | Claude helped work through the scenarios. I decided the limits and implemented them |
| Colours and style | Giving the interface a look consistent with the dark fantasy setting | The stylesheet `style.css` and the colours of the combat log | I described the atmosphere I wanted. Claude proposed palettes, and I chose and applied them |
 