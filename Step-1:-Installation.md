# Step 1: Installation

## 1. Install the plugin

Install Ultimate Save System from Fab into your engine, or copy the `UltimateSaveSystem` folder
into your project's `Plugins/` directory.

## 2. Enable it

Open **Edit > Plugins**, search for "Ultimate Save System", tick **Enabled** and restart the editor.

<!-- SS: Plugins penceresi, Ultimate Save System aranmis ve Enabled isaretli -->

## 3. Verify

After the restart, check the Output Log for the startup line:

```
LogPersistKit: PersistKit v1.0.0 initialized
```

You should also see the settings page under
**Edit > Project Settings > Plugins > Ultimate Save System**.

<!-- SS: Project Settings acik, sol agacta Ultimate Save System secili, sag panelde ayarlar gorunuyor -->

## 4. Defaults are fine

The plugin works out of the box - you do not need to change any setting to start saving.
The two settings most projects touch later:

- **Enable Autosave** - periodic automatic saves (off by default)
- **Verbose Logging** - per-actor log lines while debugging (off by default)

Every setting is explained in [Step 5: Project Settings](Step-5:-Project-Settings).

Next: [Step 2: Saving Your First Actor](Step-2:-Saving-Your-First-Actor)
