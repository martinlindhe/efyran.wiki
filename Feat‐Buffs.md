# Commands

```
/buffon, /buffoff           - toggle auto buffing
/buffit                     - buff target
/dropbuff <name>            - drop buff from all peers in zone, partial buff name match. "all" to drop all buffs
/dropinvis                  - drop invisibility on all peers in zone
```

# How auto buffing works

efyran implements auto-buffing based on class templates, with the ability to override the template on a character-by-character basis.

## Class defaults

These are configured per-server in `MacroQuest-Root\config\efyran\server__Default Buffs.lua`, example:
```lua
..[snip]..
    WAR = {
        "clr_symbol/Class|CLR",
        "clr_ac/Class|CLR",
        "dru_skin/Class|DRU",
        "shm_focus/Class|SHM",
        "enc_haste/Class|ENC",
        "shm_haste/Class|SHM/NotClass|ENC",
        "dru_fire_resist/Class|DRU",
        "enc_magic_resist/Class|ENC",
        "shm_disease_resist/Class|SHM",
        "mag_ds/Class|MAG",
    },
..[snip]..
```

## Peer override

You can override default buffs on a per-peer basis by doing XXX.

TODO document