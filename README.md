# Individual Accessories

Equip or remove hats and glasses for Jason and Lucia from the original item wheel. Choose **Individual** to change only the character you control, or **Both / Dupla** to change the selected accessory for both characters.

[Download v1.2.0](https://github.com/amatheusrrrf-wq/Individual-Accessories/releases/tag/v1.2.0) · [Source for v1.2.0](Individual-Accessories-v1.2.0-Source.zip) · [Build instructions](BUILD.md)

## Install on Windows

1. Enable **VISE (VI Script Extender)** and close the game.
2. Download **one** release ZIP, either **EN** or **PT-BR**. Both contain the same plugin filename.
3. Extract `RodaHUD.asi` into the **VISE plugins folder**. On LMB 0.8.1, the destination is `bin/plugins/RodaHUD.asi`. Remove any duplicate copies before starting the game.

To uninstall, close the game and remove only `RodaHUD.asi` from the plugins folder.

## Controls

Highlight the accessory with your mouse or controller. You can switch between the keyboard and controller without unplugging either device.

| Action | Keyboard | Controller |
| --- | --- | --- |
| Open the hat submenu | → | D-pad right |
| Open the glasses submenu | ← | D-pad left |
| Choose Individual | ↑ | D-pad up |
| Choose Both / Dupla | ↓ | D-pad down |
| Confirm with the game's usual action | Enter by default | A |
| Return to the card | ← for hats, → for glasses | Same D-pad direction |

**Confirming directly on the card uses Both.** Each new submenu starts in Both. To change only your character, select Individual and confirm while the submenu is open. Close the hat submenu before using up or down to change hat style. Mouse aiming and clicking follow your game's bindings.

## Compatibility and diagnostics

Development setup: Windows x64, LMB 0.8.1, game build 1.0.2.1 and VISE 0.9.1. The v1.2.0 input changes were tested with simulated inputs. If you report a problem, include your runner version, input device and the steps you took.

The plugin writes diagnostic events to the local VISE log. If you share a report, review it first and include only relevant `Roda` lines. The full log may contain local paths.

PortWatch verification: 

portwatch-verify-kzp4lcfqewei
