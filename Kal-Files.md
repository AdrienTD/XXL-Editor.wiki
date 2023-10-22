# Kal Files

## File organisation

**Root folder**

Old         |  New        | Description
------------|-------------|----------------------------------------------------------------
GAME.K*     | GAME.K*     | Contains objects loaded and used through the entire game
00GLOC.K*   | 00GLC.K*    | Language-specific file used in the entire game (first langauge)
01GLOC.K*   | 01GLC.K*    | " (second language)
...         | ...         |
LVL000/     | LVL000/     | Folder containing files for Level 0 (main menu)
LVL001/     | LVL001/     | Folder containing files for Level 1
LVL002/     | LVL002/     | Folder containing files for Level 2
...         | ...         |

**Level folder (LVL012 as example)**

Old         |  New        | Description
------------|-------------|----------------------------------------------------------------
LVL12.K*    | LVL012.K*   | Contains objects loaded during the level
STR12_00.K* | STR01200.K* | Contains objects loaded during sector 1
STR12_01.K* | STR01201.K* | " sector 2
...         | ...         |
00LLOC12.K* | 00LLC012.K* | Language-specific level data (first language)
01LLOC12.K* | 01LLC012.K* | " (second language)
...         | ...         | 

In Spyro DotD and the Olympic Games Xbox 360 port, the file names were changed, such that the level number uses 3 decimals instead of only 2, while keeping the 8.3 filename limit.
So LVL01.KWN becomes LVL001.KWN, STR01_02.KWN becomes STR00102.KWN, and 02LLOC01.KWN becomes 02LLC001.KWN

The extensions in the file names depend on the platform:

| Platform | Extension |
|----------|-----------|
| PC       | KWN |
| PS2      | KP2 |
| GameCube | KGC |
| PSP | KPP |
| Wii | KRV |
| Xbox 360 | KXE |
| PS3 | KP3 |
