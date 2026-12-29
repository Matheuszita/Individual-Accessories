# Build Individual Accessories v1.2.2

Extract Individual-Accessories-v1.2.2-Source.zip and use EN or PT-BR. Use ponte/foco.rs inside that archive. Windows x64, game 1.0.2.1. The bundled VISE SDK headers use ABI 1.10. See ponte/sdk/LICENSE.VISE.

## Build and run offline tests

Install Visual Studio 2022 Build Tools with desktop C++ and a Windows SDK, Rust 1.98.1 for x64 MSVC, and Python 3.13. From EN or PT-BR in PowerShell, run the following.

~~~powershell
cargo test --workspace --offline --locked
rustc --edition=2021 --test ponte/foco.rs -o target/foco_test.exe
& ./target/foco_test.exe
& ./ponte/compilar-individual.cmd transacao
& ./simulador/executar.cmd
~~~

The plugin is target/hud/RodaHUD.asi. The transacao argument enables both protection flags. Keep the simulator in its own directory. **Never install the simulated SDL3.dll.** The simulator runs the same 192 cases under 10 input profiles for each of three image layouts (original, LMB and Darner). Inspect simulador/resultado-<layout>-<profile>.txt for each run. The simulator uses the production HUD with a synthetic wheel focus, fake host, fake timing and emulated outfit operations. See the two user guides for optional RodaHUD.ini settings. Detailed state and hook traces are off in the plugin. Only status and failure messages remain. The simulator records test choices and event counters internally.

## Optional integration tests

Use an x64 Visual Studio developer shell in the source root. Replace the include directories with the local SDK include paths. check-asi.cpp was tested against the official VISE 0.9.7 and 1.2.0 headers. It uses a minimal simulated host. virtual-sdl.cpp uses two process-local virtual controllers with a real SDL3 library. Use an absolute DLL path. Neither test launches the game.

~~~bat
cl /std:c++20 /utf-8 /EHsc /I "C:\VISE-SDK\include" check-asi.cpp
check-asi.exe "%CD%\EN\target\hud\RodaHUD.asi"
check-asi.exe "%CD%\PT-BR\target\hud\RodaHUD.asi"
cl /std:c++20 /utf-8 /EHsc /I "C:\SDL3-3.4.20\include" virtual-sdl.cpp user32.lib
virtual-sdl.exe "C:\path\to\SDL3.dll"
~~~

## SHA-256 of the released RodaHUD.asi files

Build timestamps may differ when recompiling.

- PT-BR 35045e2ff6f66ca666c1721999283879281eee8b4167a8a720d56008dd97a093
- EN ff0e31b78d2fe570971b1f127d25c096a046dd352dc2700779eaa6c1e537eed5

## VISE offline core with HUD registration

The plain vise-sdk-host starts without overlay drawing. The optional offline-097 tester derives from VISE's MIT-licensed hosts/offline-demo/sdk_host.cpp. It enables HUD registration and dispatches two mock viewports. It cannot simulate story characters or native equipment operations. Put the official letilav0/VISE v0.9.7 source tree next to offline-097 under the name vise-097-offline. From this source root use the following.

~~~bat
cmake -S offline-097 -B build-097 -G "Visual Studio 17 2022" -A x64
cmake --build build-097 --config Release --target testhost
build-097\Release\testhost.exe "%CD%\EN\target\hud\RodaHUD.asi"
~~~

Profiles 8 and 9 simulate VISE XInput without SDL and forced XInput with keyboard input, respectively. They do not exercise real hardware.
