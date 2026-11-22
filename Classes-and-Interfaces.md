# 🔌 Classes and Interfaces
 
Base package: `it.unicam.cs.mpgc.rpg129795`
 
## 🧍 `character`
 
| Name | Type | Responsibility |
|---|---|---|
| `PlayerCharacter` | Class | The player character: stats, weapon, relic, actions |
| `CharacterBuilder` | Class | Builds and validates a `PlayerCharacter` |
| `Stats` | Record | HP, Defense, Evasion, Critical chance |
| `StatsModifiers` | Record | Stat bonuses and penalties |
| `CharacterClass` | Record | Class data |
| `Subclass` | Record | Subclass data, modifiers and ability |
| `ClassCatalog` | Class | Available classes and subclasses |
| `SubclassWeaponAbility` | Interface | Extra actions granted by a subclass |
| `PoisonDaggersAbility` | Class | Adds *Poisoned Attack* |
| `HolySwordAbility` | Class | Adds *Holy Strike* |
| `NoAbility` | Class | No extra action |
 
## ⚔️ `combat`
 
| Name | Type | Responsibility |
|---|---|---|
| `Combatant` | Interface | Anything that can fight |
| `AbstractCombatant` | Abstract class | Shared HP, stance and status logic |
| `CombatSession` | Class | Turns and outcome of a fight |
| `CombatAction` | Interface | A player action |
| `AttackAction` | Class | Attack with damage, type and statuses |
| `DefendAction` | Class | Defense stance |
| `DodgeAction` | Class | Dodge stance |
| `ObserveAction` | Class | Reveals the enemy's affinities |
| `CooldownAction` | Class | Adds a cooldown to another action |
| `CombatContext` | Record | Source, target and resolver of an action |
| `CombatOutcome` | Enum | Ongoing, victory, defeat |
| `Stance` | Enum | Stances and their modifiers |
| `DamageRange` | Record | Min–max damage and roll |
| `EnemyTurnResult` | Record | Result of the enemy turn |
| `DamageType` | Enum | Damage types |
| `Affinity` | Enum | Damage multipliers per affinity |
| `AffinityTable` | Record | Affinity for each damage type |
| `HitResolver` | Class | Critical, hit or miss |
| `HitResult` | Enum | Hit, miss, critical |
| `AttackResolver` | Class | Damage calculation and Curse |
| `AttackModifiers` | Record | Extra crit and damage (Analyze) |
| `AttackResult` | Record | Result of an attack |
| `ActionResult` | Record | Result of a player action |
| `StatusEffect` | Interface | A status effect |
| `DoTEffect` | Abstract class | Damage-over-time logic |
| `TimedEffect` | Abstract class | Duration-only logic (debuffs) |
| `PoisonEffect` | Class | Poison, stackable |
| `NecrosisEffect` | Class | Necrosis |
| `VulnerableEffect` | Class | +50% damage taken |
| `WeakenedEffect` | Class | −50% damage dealt |
| `StatusType` | Enum | Status types and their creation |
| `StatusApplication` | Record | Status with its chance |
| `ActiveEffects` | Class | Active statuses of a combatant |
 
## 👹 `enemies`
 
| Name | Type | Responsibility |
|---|---|---|
| `Enemy` | Interface | An enemy |
| `StandardEnemy` | Class | Enemy built from a template |
| `EnemyTemplate` | Record | Enemy data |
| `EnemyTier` | Enum | Enemy pools by floor |
| `EnemyFactory` | Class | Creates enemies |
| `RandomEnemySelector` | Class | Picks a random enemy from a pool |
| `Observable` | Interface | Can be observed |
| `EnemyBehavior` | Interface | Chooses an enemy action |
| `WeightedRandomBehavior` | Class | Weighted random choice |
| `EnemyAction` | Record | An enemy action |
| `EnemyActionType` | Enum | Attack, Analyze, Curse |
| `WeightedAction` | Record | Action with its weight |
| `CommonEnemyActions` | Class | Analyze and Curse |
| `EntryEnemies` | Class | Entrance guardians |
| `Floor1Enemies` | Class | Floor 1 enemies |
| `EnemyBestiary` | Class | All enemies, filtered by tier |
 
## 🗡️ `items`
 
| Name | Type | Responsibility |
|---|---|---|
| `Item` | Interface | Common item abstraction |
| `Weapon` | Interface | A weapon |
| `WeaponTemplate` | Record | Weapon data |
| `StartingWeapons` | Class | Starting weapons |
| `Relic` | Interface | A relic and its passive effects |
| `RelicCatalog` | Class | Available relics |
| `PilgrimsPendant` | Class | +15% max HP |
| `GrimHourglass` | Class | Crit and evasion bonus below 30% HP |
| `WatchersEye` | Class | +10% crit, reveals enemies |
| `FeatherboneCharm` | Class | +10% evasion, safer Dodge |
| `AshenRosary` | Class | Weakens the Curse |
 
## 🏰 `game`
 
| Name | Type | Responsibility |
|---|---|---|
| `GameFlow` | Class | Manages a run |
| `GameSetup` | Class | Creates `GameFlow` and its dependencies |
| `CastleEntrance` | Record | Entrances and their guardian |
| `TurnReport` | Record | Result of a full turn |
 
## 💾 `saves`
 
| Name | Type | Responsibility |
|---|---|---|
| `SaveStorage` | Interface | Save storage |
| `JsonSaveStorage` | Class | JSON file storage (Gson) |
| `SaveData` | Record | Saved data |
| `SaveManager` | Class | Converts game state to save data and back |
| `GameProgress` | Record | Loaded run progress |
 
## 🖥️ `gui`
 
| Name | Type | Responsibility |
|---|---|---|
| `RpgApplication` | Class | Starts the application |
| `ControllerFactory` | Class | Creates controllers with their dependencies |
| `MainMenuController` | Class | Main menu |
| `CharacterCreationController` | Class | Character creation |
| `CombatController` | Class | Combat screen |
| `HowToPlayController` | Class | Tutorial screen |
| `Navigator` | Interface | Screen navigation |
| `SceneNavigator` | Class | Loads screens from FXML |
| `Screen` | Enum | Available screens |
| `CombatantView` | Record | Combatant data for the view |
| `CombatMessages` | Class | Combat log messages |
| `TutorialBlock` | Record | Tutorial section |
| `TutorialContent` | Class | Tutorial content |
 
## 🔗 Interfaces and implementations
 
| Interface | Implementations |
|---|---|
| `Combatant` | `AbstractCombatant` → `PlayerCharacter`, `StandardEnemy` |
| `Enemy`, `Observable` | `StandardEnemy` |
| `CombatAction` | `AttackAction`, `DefendAction`, `DodgeAction`, `ObserveAction`, `CooldownAction` |
| `SubclassWeaponAbility` | `PoisonDaggersAbility`, `HolySwordAbility`, `NoAbility` |
| `StatusEffect` | `DoTEffect` → `PoisonEffect`, `NecrosisEffect`; `TimedEffect` → `VulnerableEffect`, `WeakenedEffect` |
| `EnemyBehavior` | `WeightedRandomBehavior` |
| `Item` | `Relic` → all relics |
| `Weapon` | `WeaponTemplate` |
| `SaveStorage` | `JsonSaveStorage` |
| `Navigator` | `SceneNavigator` |
 