# Local patch — diagnostics settings in HsMod

Fork of [Pik-4/HsMod](https://github.com/Pik-4/HsMod); branch `local-diagnostics-menu` is based on `bepinex5` at `1d0c24c`.

Change: `HsMod/ModSettingsUI.cs` surfaces the BepInEx config entries exposed by the separate `local.battlegrounds.diagnostics` plugin (`TraceSettings`) in HsMod's settings menu, using the same `ConfigEntryBase` objects so edits take effect immediately.
