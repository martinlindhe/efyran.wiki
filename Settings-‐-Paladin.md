## Level 30 example

```lua

local settings = {
    weapons = {
        main = {
            mainhand = "Poison Wind Censer", -- 2hb
        },
    },

    gems = {
        ["pal_heal"] = 1,

        ["pal_yaulp"] = 7,
    },

    self_buffs = {
    },

    combat_buffs = {
        "pal_yaulp",
    },

    healing = {
        life_support = {
            "pal_heal/HealPct|50/MinMana|5",
            "Lay on Hands/HealPct|5",
        },

        important = {
            "Mainhealer",
        },

        important_heal = {
            "Lay on Hands/HealPct|10",
        },
    },

    assist = {
        type = "Melee",
        stick_point = "Front",
    },
}

return settings
```