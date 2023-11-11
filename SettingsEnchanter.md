## Level 30 Enchanter example (Kunark era)

```lua
return {
    gems = {
        ["Weaken"] = 1,
        ["enc_magic_nuke"] = 2,
        ["enc_mez"] = 3,
        ["enc_slow"] = 4,

        ["enc_root"] = 6,
        ["enc_haste"] = 7,
        ["enc_manaregen"] = 8,
    },
    self_buffs = {
        "enc_manaregen",
        "enc_self_shield",
        "enc_magic_resist",
    },
    assist = {
        nukes = {
            main = {
                "enc_magic_nuke/MaxHP|90/NoAggro/MinMana|50/Delay|10",
            },
        },
        debuffs = {
            "enc_slow",
            "Weaken/MinMana|90",
        },
    },
}
```