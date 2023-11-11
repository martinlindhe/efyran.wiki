## Level 30 Wizard example (Kunark era)

```lua
return {
    gems = {
        ["wiz_fire_nuke"] = 1,

        ["wiz_self_shield"] = 8,
    },
    self_buffs = {
        "wiz_self_shield",
    },
    assist = {
        nukes = {
            main = {
                "wiz_fire_nuke/Delay|6/MaxHP|95/NoAggro",
            },
        },
    },
}
```