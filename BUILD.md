# Build & install

Use MSVC x64, Git, and Fatal Bullet UE4SS source at `17e30d5c`. Initialize the `deps/first/Unreal` submodule and use the matching Shipping x64 `UE4SS.dll`.

```powershell
.\build.ps1 -Ue4ssSource 'C:\src\RE-UE4SS' -Ue4ssDll 'C:\game\ue4ss\UE4SS.dll'
```

With the game closed, copy `dist/EasyGenderAndNameChange/` into `SAOFB/Binaries/Win64/ue4ss/Mods/`. The mod folder should contain `enabled.txt` and `dlls/main.dll`. Launch the game and open normal appearance customization.

## Credits

- **eluwave** — original Blueprint mod and in-game testing.
- **T3 Code** (`gpt-6.2-sol`, medium reasoning) — mod implementation and build script.
- **UE4SS Team** — UE4SS.
