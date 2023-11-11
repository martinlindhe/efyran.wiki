
## Command Reference

```

### Assisting
/assiston <filter>          - tell peers to kill current target
/assiston ${Target.ID} <filter> - tell peers to kill spawn by ID
/backoff <filter>           - call off assist
/quickburns
/longburns
/fullburns

/spellset <name>            - switch currently used spell set. default set is called "main"


## Buffs
/buffon, /buffoff           - toggle auto buffing
/buffit                     - buff target
/dropbuff <name>            - drop buff from all peers in zone, partial buff name match. "all" to drop all buffs
/dropinvis                  - drop invisibility on all peers in zone

### Interacting
/hailit                     - hail/talk to nearby NPC
/hailall                    - have all peers hail/talk to nearby NPC
/bark <text>                - have all peers say <text> to targeted NPC


## PBAE
/pbaeon                     - start PBAE
/pbaeoff                    - stop PBAE



## Following
/followon <filter>          - tell peers to follow you
/followoff                  - tell peers to stop
/movetome                   - tell peers to move to your location
/clickit                    - click a "door" object to zone
/rtz                        - run to zone. face zoneline and run /rtz to instruct bots to run forward in your direction


## Porting
/gate                       - tell peer to cast the Gate spell
/teleportbind               - WIZ: port group to bind point using "Teleport Bind" AA
/secondaryrecall            - WIZ/DRU: port to secondary bind
/cohgroup                   - MAG: summon their group with Call of the Hero


## Inventory management
/restock                    - tell peers to restock food & drink from nearby merchant
/findslot <name> <filter>   - reports equipped inventory slot (eg /findslot face /only|plate chain)
/fdi <name> <filter>        - find item by partial name and optional filter (eg /fdi crystal /only|ROG)
/fmi <name> <filter>        - find missing item by item name (all peers who lack an item)
/fmid <id>                  - find missing item by item ID (eg. for 'Shard of Dark Matter')

/listclickies               - lists every clickie on current toon
/reportclickies <filter>    - report detected auto clickes on current toon

## Group and Raid management

/recallgroup <name>         - recalls a group/raid formation
/disbandall                 - disband all peers from group/raids





## Corpse recovery
/gathercorpses              - summon nearby corpses into a pile
/naked                      - reports naked peers

/rezit                      - rez target
/aerez                      - perform ae rez

/lootmycorpse               - loot your corpse
/lootallcorpses             - tell peers to loot their corpse
/usecorpsesummoner          - summon corpse in guild lobby


## Cures
/rc                         - use radiant cure
/counters                   - report debuff counters









/gotflag                    - reports peers who got character flag
/noflag                     - reports peers who did not get character flag

/mana                       - tell peers to report mana %
/weight                     - tell peers to report current weight
/food                       - tell peers to report food & drink status



/circleme                   - line up peers in a circle around you



/medon, /medoff             - toggle auto med



/factions                   - report faction status. currently only tracks Dranik Loyalists max ally (oow t2 armor)
/factionsall                - tell all peers to report faction

/playmelody <name>          - bards: play specific song set. default name is "general"
/playmelody off             - stop melodies


/missingskills              - report untrained skills
/missingspells              - report missing spells (total or by expansion)

/coins                      - reports coin on all peers
/banker                     - summons a banker (if possible)
/autobank, /bankall         - autobanks loot listed in Tradeskills.ini
/autochange, /changeall     - change currencies at banker
/sort, /sortall             - sorts loot listed in Tradeskills.ini (move between peers)

/plon <pct>, /ploff         - toggle PL mode



/listtasks                  - lists all active tasks
/hastask <name>

/shrinkgroup                - shrink group members shrink spells/clickies
/shrinkall                  - tell all to shrink their groups

/wornaugs                   - reports all worn augs and total hp/mana/endurance/ac
/tongues                    - reports quest status for GoD Discord Skin Samples
/coaaugs                    - reports missing CoA auguments
/lucidshards                - reports missing Lucid shards

/trade                      - tell peers to accept any open trades
/handin                     - performs NPC hand-ins, see handin.lua
/wordheal                   - clerics: cast word heal (group heal with cure effect)
/aetl                       - wizard: cast AE TL spell
/mgbready                   - reports if MGB is ready to use
/count                      - report peer status (out of range or not in zone)



/dpw                        - MAG: distribute pet weapons


/bonusxpactive, /bonusxpready - report status on Lesson of the Devoted / XP potions

/weaponset <name>           - switch to named weapon set

/scribe <maxLevel>          - scribes all spells in inventory, or purchases all spells you miss from open merchant up to maxLevel
/campall                    - camp all peers to desktop
/bindgroup                  - binds all group members using Bind Affinity

/train <skill>              - train skill [language, begging, alcohol, spells, songs, hide, feign]
/languages                  - report language skills for all peers
/combineit                  - tradeskill: autocombine (uses new tradeskill window)

# Looting
/looton, /lootoff           - toggle autoloot (non-persistent. Use peer `settings.loot = true` to make it permanent)
/doloot                     - manually trigger autoloot on this peer
/setdestroyitem             - mark item on cursor for auto-destroy
/setsellitem                - mark item on cursor for auto-sell
/dosell                     - auto sell to nearby vendor
```

TODO document the remaining commands