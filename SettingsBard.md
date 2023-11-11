## Level 30 Bard example (Kunark era)

```lua
return {
    gems = {
        ["brd_nuke"] = 1,
        ["Chant of Battle"] = 2,
        ["brd_haste"] = 3,
        ["brd_eb"] = 4,

        ["Purifying Rhythms"] = 6, -- pr, dr, magic resist
        ["brd_slow"] = 7,
        ["brd_runspeed"] = 8,
    },
    songs = {
        general = {
            "brd_runspeed",             -- PERCUSSION
            "Purifying Rhythms",        -- PERCUSSION
            "brd_haste",                -- SINGING
            "Chant of Battle",          -- PERCUSSION
        },
        eb = {
            "brd_eb",
            "brd_runspeed",
        },
    },
    assist = {
        type = "Melee",
        engage_at = 98,
        nukes = {
            main = {
                "brd_nuke",
            },
        },
        debuffs = {
            "brd_slow",
        },
    }
}
```