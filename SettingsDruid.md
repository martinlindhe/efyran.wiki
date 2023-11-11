## Level 30 Druid example (Kunark era)

```lua
return {
    forage = true,
    gems = {
        ["dru_heal"] = 1,
        ["dru_snare"] = 2,
        ["dru_runspeed"] = 3,
        ["dru_fire_nuke"] = 4,

        ["dru_fire_dot"] = 6,
        ["dru_poison_cure"] = 7,
        ["dru_skin"] = 8,
    },
    self_buffs = {
        "dru_self_ds/MinMana|50",
    },
    healing = {
        life_support = {
            "dru_heal/HealPct|80/MinMana|5",
        },
        tanks = {
            "Zoro",
            "Nullius",
        },
        tank_heal = {
            "dru_heal/HealPct|68/MinMana|5",
        },
        all_heal = {
            "dru_heal/HealPct|65/MinMana|15",
        },
    },
    assist = {
        nukes = {
            main = {
                "dru_fire_nuke/MaxHP|90/NoAggro/MinMana|40/Delay|6",
            },
        },
        dots = {
            "dru_fire_dot/MaxHP|99/MaxTries|2",
            "dru_snare/MaxHP|50/MaxTries|2/Not|raid",
        },
    },
}
```