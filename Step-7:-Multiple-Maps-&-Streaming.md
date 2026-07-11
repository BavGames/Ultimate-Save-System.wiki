One slot holds your whole game - every map, separately.

## Multiple maps, one slot

Save data is chunked **per map** inside the slot file. Saving in map B does not touch map A's
data. Loading reads only the chunks of the maps currently loaded. You never need to put the
map name into the slot name.

Map identity is the map's package path (PIE prefixes are stripped), so editor saves load in
packaged builds and vice versa.

## Level streaming & sub-levels

Streamed sub-levels are supported out of the box. When a sub-level becomes visible while a
slot is mounted, only that sub-level's chunk is read and applied - the rest of the file is
not touched.

## Sync vs Async vs Streaming

| Mode | When to use |
|---|---|
| **Save/Load Game** | Small scenes, loading screens. Blocks one frame. |
| **Save/Load Game (Async)** | Default choice. File work on a background thread; result via events. |
| **Save/Load Game (Streaming)** | Very large worlds (tens of thousands to millions of records). Work is time-sliced with a per-frame budget - the game keeps running with no hitch. |

<!-- SS: Uc dugumun yan yana gorunumu (Save Game / Save Game Async / Save Game Streaming) -->

Streaming behavior is tuned with three Project Settings: **Capture Budget Ms Per Frame**,
**Streaming Memory Ceiling MB** and **Max Records Per Chunk**
(see [Step 5](Step-5:-Project-Settings)).

## Performance notes

- Actors already at their saved state cost almost nothing to restore - in a big world where
  only a fraction changed, restore work scales with the changed fraction.
- Every load logs its timing; watch it while tuning:

```
LogPersistKit: Restore: 300 in place, 0 respawned, 0 tombstoned, 0 skipped, 0 removed (2.9 ms)
```

- During async/streaming loads the player's saved position and camera are applied on the
  very first frame, so the player never watches themselves snap into place.

Next: [Step 8: Autosave & Checkpoints](Step-8:-Autosave-&-Checkpoints)
