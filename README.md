# Easy Gender and Name Change

Change your player or ArFA-sys gender and name in regular Sword Art Online: Fatal Bullet customization. Keeping the current gender opens your existing look directly in the appearance editor. The name field starts with the current name.

In the appearance editor, **Backspace** (**Select Character Data**) opens the character preset menu. From there, press **Backspace** again (**Edit Complete**) to leave customization without saving.

## Build and install

Build with MSVC x64, Git, UE4SS source at `17e30d5c`, and its matching Shipping x64 DLL. Initialize the `deps/first/Unreal` submodule before building.

```powershell
.\build.ps1 -Ue4ssSource 'C:\src\RE-UE4SS' -Ue4ssDll 'C:\game\ue4ss\UE4SS.dll'
```

## Credits

- **eluwave** for the original Blueprint mod and in-game testing.
- **T3 Code (`gpt-6.2-sol`, medium reasoning)** for the mod implementation and build script.
- **UE4SS Team** for developing and maintaining UE4SS.

## Community

[SAO Modding Discord](https://discord.gg/7DDZ8G7eH8)
