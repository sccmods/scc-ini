# ENGINE INI OVERRIDES

Changes the game's own INI settings from ConvictionINI_&lt;Name&gt;.ini files.

Co-op: both players need it (it is part of the CO-OP CODE).

## Install

In [SCC Mod Manager](https://github.com/sccmods/modmanager), press **+** and pick **ENGINE INI OVERRIDES**.

## Notes

- [ini-overrides](https://github.com/sccmods/notes/blob/main/ini-overrides.md)

## Build

Clone [sccmods/modmanager](https://github.com/sccmods/modmanager), run `clone.bat` (puts this repo in
`mods\INI\`), then `build.bat INI`. Needs Visual Studio 2022+ with the x86 C++ tools.

## License

MIT ([LICENSE](LICENSE)), except `templates/`: those are the game's own settings files with
Ubisoft's comments, copied from Splinter Cell: Conviction. They stay Ubisoft's and aren't covered.
