# Build Individual Accessories v1.2.0

Extract `Individual-Accessories-v1.2.0-Source.zip` from the repository root and open the `EN` or `PT-BR` folder. Each contains a complete build for that language. The standalone `accessory_focus.rs` and the v1.1.0 source archive are historical files. Use `ponte/foco.rs` from the v1.2.0 archive for this release.

## Windows x64

Use Rust 1.98.1 for the MSVC x64 target and Visual Studio 2022 Build Tools with Desktop development with C++ and a Windows SDK. Run these commands in PowerShell from the chosen language folder.

```powershell
cargo test --workspace --offline --locked
rustc --edition=2021 --test ponte/foco.rs -o target/foco_test.exe
& ./target/foco_test.exe
& ./ponte/compilar-individual.cmd transacao
```

The last command enables `RODA_GUARD` and `RODA_TRANSACAO`, builds the Rust and C++ plugin and runs the simulated VISE SDK test. The output is `target/hud/RodaHUD.asi`. These tests do not launch the game. The SDK license is in `ponte/sdk/LICENSE.VISE`.

## Verify the release

Run `Get-FileHash .\RodaHUD.asi -Algorithm SHA256` on the file extracted from the release ZIP. The hashes below apply to the published plugins. Rebuilding from the same source can produce different PE timestamps.

| Language | SHA-256 of the published RodaHUD.asi |
| --- | --- |
| EN | `2ecb11680349f7d434dc3233410408cf495e54b8b35a94eebb07d667b45507be` |
| PT-BR | `7968f9df58679511a1614e95ea10c1d1befa504f02417b1b85f19af4af820bb3` |
