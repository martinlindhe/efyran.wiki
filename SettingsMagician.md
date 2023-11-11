## Level 30 Magician example (Kunark era)

```lua
return {
    gems = {
        ["mag_fire_nuke"] = 1,
        ["mag_pet_weapon"] = 2,
        ["mag_pet_heal"] = 3,
        ["mag_pet_haste"] = 4,

        ["mag_ds"] = 6,
        ["mag_water_pet"] = 7,
        ["mag_self_shield"] = 8,
    },
    self_buffs = {
        "mag_self_shield",
    },
    assist = {
        nukes = {
            main = {
                "mag_fire_nuke/MaxHP|95/NoAggro/Delay|6",
            },
        },
    },
    pet = {
        heals = {
            "mag_pet_heal/HealPct|40",
        },
        buffs = {
            "mag_pet_haste",
        },
        taunt = false,
        weapons = {
            "mag_pet_weapon",
            "mag_pet_weapon",
        },
    },
}
```