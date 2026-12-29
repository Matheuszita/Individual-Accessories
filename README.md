# Individual Accessories

Equip or remove hats and glasses for Jason and Lucia from the original item wheel. Choose **Individual** to change only the character you control, or **Both / Dupla** to change the selected accessory for both characters.

[Download v1.2.2](https://github.com/Matheuszita/Individual-Accessories/releases/tag/v1.2.2) · [Source for v1.2.2](Individual-Accessories-v1.2.2-Source.zip) · [Build instructions](BUILD.md)

## Final release — v1.2.2

This is my final release. I won’t be publishing further updates. The source, build instructions and regression tests are available for anyone who wants to fork the project and continue development.

**Darner + VISE 1.2.0** can report a different executable size after a restart. The plugin now recognizes that layout alongside the original and LMB 0.9.1 layouts. All four outfit function checks remain in place.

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

## Verification

Windows x64, game 1.0.2.1. The Portuguese v1.2.2 build was tested in game on Darner v2026.12.24.04 with VISE 1.2.0. That session reported the original image layout. Both language builds passed the 192-case simulation across 10 input profiles for each of the three image layouts. The simulator uses a mock VISE host. The game binaries and saves are not distributed.

## Português

Esta é minha última versão. Não vou publicar novas atualizações. Deixo o código-fonte, o guia de compilação e os testes disponíveis para quem quiser criar um fork e continuar o projeto.

Testei a v1.2.2 em jogo no Darner com VISE 1.2.0. O Darner com VISE 1.2.0 pode informar um tamanho de executável diferente após reiniciar. A versão 1.2.2 reconhece esse formato e preserva o suporte ao LMB 0.9.1 e ao formato original.

Baixe o ZIP PT-BR e feche o jogo. No LMB 0.9.1, coloque RodaHUD.asi na pasta plugins ao lado de larp.exe. No Darner, use native/plugins. Use apenas um idioma. Para remover, feche o jogo e retire o plugin.

Na roda de itens, destaque o boné e aperte → ou destaque os óculos e aperte ←. Escolha ↑ Individual ou ↓ Dupla e confirme dentro do painel com o comando normal de equipar. Confirmar no cartão normal usa Dupla. Consulte o LEIA-ME para configurar as teclas.

PortWatch verification: 

portwatch-verify-kzp4lcfqewei
