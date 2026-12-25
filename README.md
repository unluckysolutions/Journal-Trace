[README.md](https://github.com/user-attachments/files/36842291/README.md)
# JournalTrace

Reads the file history Windows keeps (the NTFS USN Journal) and shows what was created, renamed and deleted on a drive. This version, improved by [Unlucky](https://github.com/unluckysolutions), also points out suspicious DLLs, drivers and renames.

![JournalTrace main window](docs/main.png)

**[Download JournalTrace.exe](JournalTrace.exe)** (version 2.0)

## Features

- **Drive history:** lists every change with its date, reason and folder, as a grid or a directory tree.
- **Scan Sideloading:** finds DLLs outside their expected path, using the [HijackLibs](https://hijacklibs.net) list. Shows the signature, the SHA-256 and which program is using the DLL at that moment.
- **Vulnerable drivers:** checks drivers against the [LOLDrivers](https://www.loldrivers.io) list by hash, so a renamed driver is still recognized.
- **Renames:** highlights disguised programs, such as `photo.jpg` that became `photo.exe`.
- **Whole disk scan:** includes DLLs and drivers that were already on the drive before the period the journal covers.
- **Recreated journal warning:** tells you when the history may have been wiped.
- **Export:** saves what is on screen as CSV.

Available in English and Portuguese.

### Scan Sideloading

![Suspicious DLLs grouped by risk](docs/sideloading.png)

### Renames

![Renamed programs grouped by risk](docs/renames.png)

*The screenshots use demo files.*

## Download

There is nothing to install: download [JournalTrace.exe](JournalTrace.exe) and open it.

You need:

- Windows 10 or 11, with an NTFS drive
- .NET Framework 4.8
- Administrator rights, which Windows requires to read the journal

The executable is not digitally signed, so Windows may show a warning when you open it. To confirm you have the original file, compare its SHA-256:

```text
F4065241BBA5FA9AB61BB71FBA290060DC2D6FFAB4776850E22ACF8C6ECF49E1
```

In PowerShell, from the folder where you saved it:

```powershell
Get-FileHash .\JournalTrace.exe
```

## How to use

1. Open `JournalTrace.exe` and accept the administrator prompt.
2. Go to **Drive > Select** and choose the drive.
3. Click **Drive > Scan** and wait for it to finish.
4. Choose a view in the **Layout** menu.
5. To include the entire drive, click **Scan whole disk** in Scan Sideloading or Vulnerable drivers.

Right-click a row to copy a value or open its folder. To change the language, use the **Language** menu.

## Reading the results

| Risk | Meaning |
|---|---|
| High | Matches a known abuse pattern. Look at these first |
| Medium | Unusual, but with weaker signs |
| Low | Probably legitimate. Hidden until you check "Show low risk" |

**A result is a lead, not proof.** Portable programs, programming projects and graphics card tools can show up as high with nothing wrong.

## Limitations

- The journal has a limited size and drops its oldest records. On a busy computer it may cover only a few hours.
- Only DLLs and drivers in the lists are recognized. The lists are built into the program (version of December 24, 2026).
- "In use by" is only valid at the moment of the scan.
- Some protected processes cannot be read, even as administrator.

## Credits

Based on the original [JournalTrace](https://github.com/ponei/JournalTrace) by ponei, with the idea and translated reasons by Lordyzagat (Copyright © 2020). Modified by Unlucky in December 2026.

The project uses:

- [OpenByFileId](https://github.com/nolanblew/openbyfileid) by nolanblew: finds the path of a file from its identifier.
- [USN Journal wrapper](https://www.dreamincode.net/forums/blog/1017-stcroixskippers) by StCroixSkipper: gives C# access to the journal.
- [HijackLibs](https://hijacklibs.net) by Wietze Beukema and contributors (GPL v3.0): DLL list.
- [LOLDrivers](https://www.loldrivers.io) by MagicSword and contributors ([Apache 2.0](licenses/LOLDrivers-LICENSE.txt)): driver list. Only names, categories and hashes are included.

## License

[GNU General Public License v3.0](LICENSE). You may use, modify and distribute it, as long as you keep the same license. The program comes with no warranty.

To get the source code of this version, ask on [Discord](https://discord.com/users/368149747216678913).

## Contact

[GitHub](https://github.com/unluckysolutions) · [Discord](https://discord.com/users/368149747216678913)
