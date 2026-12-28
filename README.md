# Individual Accessories

Equip or remove hats and glasses for Jason and Lucia from the original item wheel. Choose **Individual** to change only the character you control, or **Both / Dupla** to change the selected accessory for both characters.

[Download v1.2.1](https://github.com/Matheuszita/Individual-Accessories/releases/tag/v1.2.1) · [Source for v1.2.1](Individual-Accessories-v1.2.1-Source.zip) · [Build instructions](BUILD.md)

## Changes in 1.2.1

**The submenu and Individual mode work again on LMB 0.9.1.** Native Setup changed the executable image size, so the mod no longer recognized the wheel or enabled partner protection. The mod now recognizes both layouts and checks all four outfit functions before enabling protection.

- Choose SDL3 or VISE XInput, or let the mod select automatically.
- Configure alternate navigation and confirmation keys for custom keyboard and mouse layouts.
- Removed detailed input, character and outfit traces from the public plugin.

## Install on Windows

1. Enable **VISE (VI Script Extender)** and close the game.
2. Download **one** release ZIP, either **EN** or **PT-BR**. Both contain the same plugin filename.
3. Extract `RodaHUD.asi` into the **VISE plugins folder**. On **LMB 0.9.1** use **plugins/RodaHUD.asi** under the folder containing larp.exe. On **Darner** use **native/plugins/RodaHUD.asi**. On LMB 0.8.1, the destination is `bin/plugins/RodaHUD.asi`. Remove any duplicate copies before starting the game.

To uninstall, close the game and remove only `RodaHUD.asi` from the plugins folder.

## Controls

Highlight the accessory with your mouse or controller. You can switch between the keyboard and controller without unplugging either device.

| Action | Keyboard | Controller |
| --- | --- | --- |
| Open the hat submenu | → | D-pad right |
| Open the glasses submenu | ← | D-pad left |
| Choose Individual | ↑ | D-pad up |
| Choose Both / Dupla | ↓ | D-pad down |
| Confirm with the game's usual action | Your equip key or left click | A |
| Return to the card | ← for hats, → for glasses | Same D-pad direction |

**Confirming directly on the card uses Both.** Each new submenu starts in Both. To change only your character, select Individual and confirm while the submenu is open. Close the hat submenu before using up or down to change hat style. Mouse aiming and clicking follow your game's bindings.

## Input settings

Use the equip button already bound in the game. Default confirmation detection covers Enter, Shift and left click. To use a custom layout, create RodaHUD.ini beside the plugin and restart. For example, if your wheel uses left click and the arrows change hat style, try the following.

~~~ini
[Input]
Navigation=IJKL
Confirm=Mouse1
Controller=Auto
~~~

J opens glasses, L opens hats, I selects Individual and K selects Both. Use Navigation=Arrows to restore the default arrows. Controller options are Auto, SDL and XInput. See the guide in your ZIP for more bindings.

## Tested setups

Windows x64, game 1.0.2.1. Gameplay checks used the Portuguese development builds on LMB 0.9.1 with VISE 1.2.0 and Darner with VISE 0.9.7. Both final builds passed offline checks after diagnostic cleanup. Each passed the same 192 scenarios across 10 simulated input profiles.

## Português

A abinha e o modo Individual voltaram a funcionar no LMB 0.9.1. O novo executável mudou de tamanho e o mod deixou de reconhecer a roda. A versão 1.2.1 reconhece os dois formatos e mantém as verificações de proteção do parceiro.

Baixe o ZIP PT-BR e feche o jogo. No LMB 0.9.1, coloque RodaHUD.asi na pasta plugins ao lado de larp.exe. No Darner, use native/plugins. Use apenas um idioma. Para remover, feche o jogo e retire o plugin.

Na roda de itens, destaque o boné e aperte → ou destaque os óculos e aperte ←. Escolha ↑ Individual ou ↓ Dupla e confirme dentro do painel com o comando normal de equipar. Confirmar no cartão normal usa Dupla. Consulte o LEIA-ME para configurar as teclas.

PortWatch verification: 

portwatch-verify-kzp4lcfqewei
