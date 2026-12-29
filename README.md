# Individual Accessories

Equip or remove hats and glasses for Jason and Lucia from the original item wheel. Choose **Individual** to change only the character you control, or **Both / Dupla** to change the selected accessory for both characters.

[Download v1.2.2](https://github.com/Matheuszita/Individual-Accessories/releases/tag/v1.2.2) · [Source for v1.2.2](Individual-Accessories-v1.2.2-Source.zip) · [Build instructions](BUILD.md)

## Final release — v1.2.2

This is my final release. I won’t be publishing further updates. The source, build instructions and regression tests are available for anyone who wants to fork the project and continue development.

### Fixed in v1.2.2 — Darner with VISE 1.2.0

- **What players saw.** After restarting from the F1 menu, the hat and glasses submenu could disappear. VISE still loaded RodaHUD.asi, but the mod could no longer identify the highlighted card or prevent the game from copying an accessory to the other character.
- **Why it happened.** With the same Darner build, VISE reported the original game image on startup and the native Darner image after the restart. The two sizes differ. v1.2.1 rejected the second one and logged `RodaGuard unsupported target`.
- **What changed.** v1.2.2 recognizes both images when reading wheel focus and checking outfits. The four function checks still run before Individual protection starts. You can keep your existing controls and RodaHUD.ini.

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

Windows x64, game 1.0.2.1. The Portuguese v1.2.2 build was tested in game on Darner v2026.12.24.04 with VISE 1.2.0. The first launch reported the original image layout. After the F1 restart, the log confirmed `RodaGuard ready` on the native Darner layout. Both language builds passed the 192-case simulation across 10 input profiles for each of the three image layouts. The simulator uses a mock VISE host. The game binaries and saves are not distributed.

## Português

Esta é minha última versão. Não vou publicar novas atualizações. Deixo o código-fonte, o guia de compilação e os testes disponíveis para quem quiser criar um fork e continuar o projeto.

### Correção da v1.2.2 — Darner com VISE 1.2.0

- **O que acontecia.** Depois de reiniciar pelo menu F1, a abinha do boné e dos óculos podia sumir. O VISE carregava o RodaHUD.asi, mas o mod deixava de identificar o cartão destacado e de impedir que o jogo copiasse a peça para o outro personagem.
- **Por que acontecia.** Mesmo sem atualizar o Darner, o VISE identificava o executável original na abertura e o executável nativo do Darner após reiniciar. Como os tamanhos são diferentes, a v1.2.1 rejeitava o segundo e registrava `RodaGuard unsupported target`.
- **O que mudou.** A v1.2.2 reconhece os dois formatos ao ler o foco da roda e conferir os acessórios. O mod continua verificando as quatro funções antes de ativar a proteção do modo Individual. Pode manter seus controles e o RodaHUD.ini.

**Testes.** Testamos em jogo no Darner v2026.12.24.04 com VISE 1.2.0. Depois de reiniciar pelo F1, o log confirmou `RodaGuard ready` no executável nativo. Os dois idiomas passaram nos 192 casos simulados em 10 perfis de entrada para cada formato, incluindo o LMB 0.9.1.

Baixe o ZIP PT-BR e feche o jogo. No LMB 0.9.1, coloque RodaHUD.asi na pasta plugins ao lado de larp.exe. No Darner, use native/plugins. Use apenas um idioma. Para remover, feche o jogo e retire o plugin.

Na roda de itens, destaque o boné e aperte → ou destaque os óculos e aperte ←. Escolha ↑ Individual ou ↓ Dupla e confirme dentro do painel com o comando normal de equipar. Confirmar no cartão normal usa Dupla. Consulte o LEIA-ME para configurar as teclas.

PortWatch verification: 

portwatch-verify-kzp4lcfqewei
