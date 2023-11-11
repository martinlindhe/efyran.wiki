## Level 30 Monk example (Kunark era)

```lua
return {
    healing = {
        life_support = {
            "Mend/HealPct|99",  -- at 99% for skill-ups
        },
    },
    assist = {
        type = "Melee",
        engage_at = 100,
        abilities = {
            "Round Kick",
            "Tiger Claw",
            "Feign Death/PctAggro|95|HealPct|70",
        },
    },
}
```