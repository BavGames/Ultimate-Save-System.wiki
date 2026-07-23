## 1. Install the plugin

Install Ultimate Save System from Fab into your engine, or copy the `UltimateSaveSystem` folder
into your project's `Plugins/` directory.

## 2. Enable it

Open **Edit > Plugins**, search for "Ultimate Save System", tick **Enabled** and restart the editor.

<img width="931" height="563" alt="image" src="https://github.com/user-attachments/assets/f3f1b17a-a3b8-4bf3-8bc0-58e7c9e58267" />

## 3. Verify

After the restart, check the Output Log for the startup line:

```
LogUSS: Ultimate Save System v1.0.0 initialized
```

You should also see the settings page under
**Edit > Project Settings > Plugins > Ultimate Save System**.

<img width="934" height="564" alt="image" src="https://github.com/user-attachments/assets/2650c379-7adc-473e-89c3-fc43a7df20e4" />

## 4. Defaults are fine

The plugin works out of the box - you do not need to change any setting to start saving.
The two settings most projects touch later:

- **Enable Autosave** - periodic automatic saves (off by default)
- **Verbose Logging** - per-actor log lines while debugging (off by default)

Every setting is explained in [Step 05: Project Settings](Step-05:-Project-Settings).

Next: [Step 02: Saving Your First Actor](Step-02:-Saving-Your-First-Actor)
