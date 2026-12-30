# Installation and save safety

[Back to Horadric Nexus](../README.md)

## 1. Supported configuration

| Component | Version |
| --- | --- |
| Operating system | Windows 10/11 x64 |
| Diablo II: Resurrected | 3.4.0 |
| D2RLoader | 1.4.2-beta |
| Horadric Nexus | 1.0.0 public beta |
| Runtime | Microsoft Visual C++ 2015–2022 x64 |
| Play mode | Offline single-player, keyboard and mouse |

Get D2RLoader from its [official download page](https://d2rloader.net/download.html). The Nexus installer does not bundle, download or replace the game or loader executables.

The tested configuration is the intended starting point for the public beta. Compatibility with other game/loader versions, third-party mods or unusual stash layouts has not been established.

## 2. First installation

1. Close both the game and D2RLoader. Make your own full backup of your Saved Games profile before changing anything.
2. If you already use an expanded stash, ensure **pages beyond page 50 contain no items or gold** before installing Nexus for the first time. Put items and gold into pages 1–50 or your characters as appropriate.
3. Download the installer and matching checksum file from [GitHub Releases](https://github.com/PureJavaMan/Horadric-Nexus/releases).
4. Compare the installer SHA-256 against the published checksum. For example, from PowerShell in the download directory:

   ```powershell
   Get-FileHash .\HoradricNexus-1.0.0-Setup.exe -Algorithm SHA256
   ```

5. Run Setup. Select the directory containing both `D2R.exe` and `D2RLoader.exe`.
6. Read all safety messages. Setup verifies its plugin payload, backs up the Saved Games profile, loader configuration and existing Nexus DLLs, then installs the matching plugin set.
7. With your consent, Setup can increase the loader's global shared-stash capacity to at least 200 pages. It never reduces existing capacity. Nexus exposes 50 regular shared pages and reserves later pages for its collection.
8. When Setup has finished successfully, launch D2RLoader and select an offline character.

> [!WARNING]
> Do not start the game while Setup is running. If Setup stops at a safety warning, do not try to bypass it.

## 3. Existing Nexus installations

An approved update with a recognized, complete Nexus plugin set and compatible collection layout can retain occupied collection pages. Setup stops for unsafe or unrecognized configurations, including mixed or unknown Nexus DLLs, downgrades and incompatible layouts.

**Do not move an existing Nexus collection just to bypass a warning.** Keep your current installation and backups intact and ask for help through [Issues](https://github.com/PureJavaMan/Horadric-Nexus/issues).

Setup does not attempt to automatically migrate or merge collection banks.

## 4. LoD and RotW

LoD and RotW maintain separate shared stashes. Softcore and Hardcore also have separate saves. Changing a character's expansion type does not transfer the shared stash.

If you intend to move items through the game's own character conversion, back up your saves first and move the desired items to the character's inventory or personal stash before conversion. Do not overwrite a newer collection. No automatic migration or live stash converter is included.

## 5. Backups and removal

Setup does not modify character or shared-stash save files during installation. It stores verified backups under:

```text
%LOCALAPPDATA%\Horadric Nexus\Backups
```

Installer logs:

```text
%LOCALAPPDATA%\Horadric Nexus\InstallerLogs
```

Before uninstalling, **empty the Crucible on every character that has used it**, then close the game and loader. Uninstall removes only the recognized Nexus plugin set, preserves save files and backups, and does not reduce stash capacity. Nexus collection pages require appropriate software to access; do not assume the standard game interface will expose them.

Never restore an older stash over a newer collection without understanding what will be replaced.

## 6. Interrupted installation

If Setup reports an unresolved transaction, keep the game and loader closed. Do not manually remove the transaction journal or its associated backup. The installed recovery command, when appropriate, is:

```text
%LOCALAPPDATA%\Horadric Nexus\Installer\Recover-Setup.cmd
```

Recovery only restores verified plugin/configuration state; it does not restore game saves. If the recovery check refuses to proceed, preserve the files and seek help through [Issues](https://github.com/PureJavaMan/Horadric-Nexus/issues).

## 7. Getting help

Include the Nexus, game and D2RLoader versions, whether the problem occurred during installation or gameplay, the exact warning or error, and steps to reproduce it. Redact personal paths and account details. Do not post private saves or complete unredacted logs.
