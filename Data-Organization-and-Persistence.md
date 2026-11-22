# 💾 Data Organization and Persistence
 
## 📂 Data organization
 
**Game content** is static and defined in code as immutable records, collected in catalogs:
 
| Data | Record | Catalog |
|---|---|---|
| Classes and subclasses | `CharacterClass`, `Subclass` | `ClassCatalog` |
| Weapons | `WeaponTemplate` | `StartingWeapons` |
| Relics | `Relic` implementations | `RelicCatalog` |
| Enemies | `EnemyTemplate` | `EntryEnemies`, `Floor1Enemies` → `EnemyBestiary` |
| Entrances | `CastleEntrance` | `CastleEntrance.all()` |
 
Every element has a unique **id**, used to find it in its catalog.
 
**The state of a run** (character, entrance, current floor, current enemy and fight) is held by `GameFlow` while the game is running.
 
---
 
## 💾 Persistence
 
The game is saved to a **JSON file** using the **Gson** library, in the user's home folder:
 
```
~/.rpg129795/save.json
```
 
### What is saved
 
Only the minimum needed to rebuild the run is saved, in the `SaveData` record:
 
```json
{
  "playerName": "Adriano",
  "classId": "paladin_id",
  "subclassId": "holy_sword",
  "relicId": "ashen_rosary",
  "currentHp": 54,
  "entranceId": "castle_gates",
  "floor": 1
}
```
 
Class, subclass, relic and entrance are saved as **ids**, not as whole objects. Status effects and cooldowns are not saved, because they are reset at the end of every fight and the game can only be saved after a victory.
 
### How it works
 
| Class | Role |
|---|---|
| `SaveStorage` | Interface: save, load, check and delete the save data |
| `JsonSaveStorage` | Implementation that writes and reads the JSON file with Gson |
| `SaveManager` | Converts the game state into `SaveData` and back |
| `GameProgress` | The rebuilt run: player, entrance and floor |
 
- **Saving:** `SaveManager` turns the character, the entrance and the next floor into a `SaveData`, which `JsonSaveStorage` writes to file.
- **Loading:** `JsonSaveStorage` reads the `SaveData`; `SaveManager` finds class, subclass, relic and entrance in their catalogs through their ids, rebuilds the character with `CharacterBuilder` and restores its HP.
`SaveManager` depends only on the `SaveStorage` interface, and the concrete implementation is chosen in `GameSetup`. The storage format can therefore be changed (e.g. a database) by writing a new implementation, without modifying the rest of the game.
 