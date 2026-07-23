Three steps: add the component, mark the variables, call save.

## 1. Add the Saveable Component

Open your actor Blueprint and add a **Saveable Component** (search "Saveable" in the
Add Component menu). That is all an actor needs to be part of every save.

<img width="656" height="393" alt="image" src="https://github.com/user-attachments/assets/94feb485-2363-4d39-9eed-6f91b330b708" />

## 2. Mark variables as SaveGame

Select a variable, open the Details panel and tick **Save Game**. Only variables with this
flag are saved - everything else is ignored. This works on the actor itself and on any of
its components.

<img width="548" height="641" alt="image" src="https://github.com/user-attachments/assets/fb231bf4-372b-4bc1-94a9-1362760767f3" />

Supported types: int, float, bool, string, name, text, vector, rotator, transform, enums,
structs (including nested), arrays, maps, sets, object and soft object references.

## 3. Save and Load

Call **Save Game** and **Load Game** from anywhere in Blueprint (they are in the
"Ultimate Save System" category). Both take a slot name - any string you like.

<img width="639" height="641" alt="image" src="https://github.com/user-attachments/assets/fd81e4bf-6875-4e68-b9a9-de294482ff21" />

That is the whole setup. On load, the actor's transform, its SaveGame variables and its
saved components are restored. Runtime-spawned actors are respawned automatically, and
actors you destroyed stay destroyed.

## What gets saved per actor

- The actor's world transform (optional, on by default)
- Every SaveGame variable on the actor
- Every SaveGame variable on its components (see policy in Step 03)
- Component transforms - including physics-simulated meshes, restored in world space
- ISM / HISM / foliage per-instance transforms
- Whether the actor was destroyed (tombstone)

## Reacting to save/load

Implement the **USS Saveable** interface on the actor to receive events:

- **On Pre Save** - fires right before capture (flush transient state into SaveGame vars here)
- **On Saved** - fires right after capture
- **On Loaded** - fires after the actor's state has been restored (update visuals here)

<img width="551" height="312" alt="image" src="https://github.com/user-attachments/assets/e05b88a3-a2c5-42a1-8a35-61e0843fcbb7" />

Next: [Step 03: Saveable Component](Step-03:-Saveable-Component)
