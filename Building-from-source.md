# Building from source

Run Gradle with JDK 25 and keep JDK 21 available as a toolchain. The supported targets are listed in [versions.json](https://github.com/TAS-69/Subby/blob/main/versions.json).

```powershell
.\gradlew.bat -Pplatform=paper :core:test :paper:build
.\scripts\build-parallel.ps1 -JavaHome 'C:\path\to\jdk-25'
.\scripts\package-release.ps1
```

The parallel build script requires PowerShell 7. `build-all.ps1` provides a sequential alternative for Windows PowerShell.

Installable JARs and bundles are written to `dist/<version>`. Packaging checks for 33 installable JARs: 16 Fabric, 16 NeoForge and one Paper plugin. General guides live in this wiki; download bundles link here through their README.

[Validation and limitations →](Validation)
