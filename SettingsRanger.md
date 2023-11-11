## Level 30 Ranger example (Kunark era)

```lua
return {
    forage = true,
    gems = {
        ["rng_heal"] = 1,

        ["rng_snare"] = 7,
        ["rng_self_ds"] = 8,
    },
    self_buffs = {
        "rng_self_ds",
    },
    healing = {
        life_support = {
            "rng_heal/HealPct|30",
        },
    },
    assist = {
        engage_at = 98,
        abilities = {
            "Kick",
        },
        dots = {
            "rng_snare/MaxHP|40/MaxTries|2/Not|raid",
        },
    },
}
```