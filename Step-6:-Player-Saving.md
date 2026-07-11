Players are saved separately from the world, keyed by a stable player id, so their data
follows them across maps and sessions - in single player and multiplayer.

## Setup

Add a **Saveable Component** to your player pawn and mark its variables (health, inventory)
as SaveGame - exactly like any other actor. That is all.

<!-- SS: Karakter BP'sinde Saveable Component + SaveGame isaretli birkac degisken -->

## What is saved per player

- PlayerState and PlayerController SaveGame variables
- The full pawn record: SaveGame variables, saved components, transforms
- **Position and camera rotation, per map** - inventory travels with the player,
  but where they stand belongs to each map (see below)

## Per-map positions

Each map keeps its own player pose. Save in the Cave, travel to Town, save again - loading
in either map puts the player where they stood **in that map**. Entering a map with no saved
pose leaves the player at the PlayerStart, and the log says so:

```
LogPersistKit: Player ... has no saved pose for level '/Game/Maps/Town'; leaving them at the spawn point.
```

## Pawn policies

Set under Project Settings > Multiplayer > **Player Pawn Policy**:

### Restore Into Current Pawn (default)

The GameMode spawns its normal pawn, and the saved state is poured into it. Possession is
never touched. Right for session games, shooters, RPGs.

### Persistent World Pawn (Survival)

The pawn also lives in the world as a body: log off and the body stays (like ARK).
On load/join the system finds the player's body by identity.

- **Auto Possess Saved Pawn** on: the body is possessed automatically, the fresh
  GameMode pawn is removed.
- Off (default): you decide when, using **Find Player Pawn** and
  **Possess Saved Player Pawn**.

<!-- SS: PersistentWorldPawn + PossessSavedPlayerPawn kullanan kucuk BP grafigi -->

## Saving on quit

Player data is captured from **connected** players - a save that runs after a player left
cannot see them. Save while in game (autosave covers this), and on quit use
**Autosave Now** with **Synchronous = true** from a point where players are still connected.

Next: [Step 7: Multiple Maps & Streaming](Step-7:-Multiple-Maps-&-Streaming)
