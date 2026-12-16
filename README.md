# Nexcore Glasses

[Vision OS](https://github.com/sams930771/Nexcore-Glasses/blob/dev/vision-os/VisionOS.lua) runs on Advanced Peripherals Smart Glasses.

## Replacing the artwork

Open `VisionOS.lua` in a desktop editor and find `local armorSkins = {`. Each entry holds one PNG encoded as Base64. Replace only the entry for the artwork you want to swap.

For example, put `vitals.png` in your current folder and run these two lines in PowerShell.

```powershell
$png = [Convert]::ToBase64String([IO.File]::ReadAllBytes((Resolve-Path 'vitals.png').Path))
Set-Clipboard -Value ('    vitals = "{0}",' -f $png)
```

Paste over the entire `vitals = "...",` line in `armorSkins`. Keep it on one line, including the quotes and trailing comma. For another image, change both the filename and the entry name in the commands.

| PNG | Entry in `armorSkins` |
| --- | --- |
| `compass.png` | `compass` |
| `control_menu.png` | `control` |
| `control_selection.png` | `controlSelected` |
| `devices.png` | `devices` |
| `minimap_frame.png` | `map` |
| `projected_terminal.png` | `terminal` |
| `right_gauges.png` | `gauges` |
| `supply_selection.png` | `supplySelection` |
| `supply_terminal.png` | `supplyFrame` |
| `vitals.png` | `vitals` |

Use RGBA PNGs and keep the same proportions and slot positions as the artwork you replace. Leave the minimap opening and vitals meter slots transparent. The program draws the live numbers and item names, so leave those spaces blank.

Save the Lua file, copy it to the glasses under a new filename, and run that copy to check the fit. The PNGs are embedded, so the Lua file is all the glasses need for the artwork.
