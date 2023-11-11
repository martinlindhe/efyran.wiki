## Level 30 bard example

```lua
local settings = {

    loot = true,
    forage = false,

    weapons = {
        main = {
            mainhand = "Dragoon Dirk",
            offhand = "Hand Drum",
        },
        pl = {
            mainhand = "Rusty Short Sword",
        },
    },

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

    self_buffs = {
    },
    healing = {
        life_support = {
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

return settings
```