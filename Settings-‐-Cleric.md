## Level 30 Cleric example.

Note: This cleric uses a specific heal spell in order to preserve mana. You can replace `Healing` in the example below with `clr_heal` to auto-use the strongest heal spell you currently have.

```lua
return {
    gems = {
        ["Healing"] = 1,
        ["clr_ac"] = 2,
        ["clr_symbol"] = 3,
        ["Divine Aura"] = 4,

        ["clr_nuke"] = 6,
        ["Cure Disease"] = 7,
        ["clr_rez"] = 8,
    },

    self_buffs = {
    },

    healing = {
        life_support = {
            "Healing/HealPct|80/MinMana|5",
            "Divine Aura/HealPct|40/MinMobs|2/Not|raid",  -- 15 min reuse, 18s invuln
        },

        tanks = {
            "Zoro",
            "Nullius",
        },

        tank_heal = {
            "Healing/HealPct|85/MinMana|5",
        },

        all_heal = {
            "Healing/HealPct|75/MinMana|20",
        },
    },

    assist = {
        nukes = {
            main = {
                --"clr_nuke/NoAggro/Gem|7/MinMana|30/Not|raid",
            }
        },
    },
}
```