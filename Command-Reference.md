### Assisting
```
/assiston <filter>          - tell peers to kill current target
/assiston ${Target.ID} <filter> - tell peers to kill spawn by ID
/backoff <filter>           - call off assist
/quickburns
/longburns
/fullburns
/spellset <name>            - switch currently used spell set. default set is called "main"
/weaponset <name>           - switch to named weapon set
```

## Buffs
```
/buffon, /buffoff           - toggle auto buffing
/buffit                     - buff target
/dropbuff <name>            - drop buff from all peers in zone, partial buff name match
/dropbuff all               - drop all buffs
/dropinvis                  - drop invisibility on all peers in zone
```

### Interact
```
/hailit, /hailall           - hail/talk to nearby NPC
/bark <text>                - have all peers say <text> to targeted NPC

/trade                      - tell peers to accept any open trades
/handin                     - performs NPC hand-ins, see handin.lua
```

## PBAE
```
/pbaeon                     - start PBAE
/pbaeoff                    - stop PBAE
```

## Following
```
/followon <filter>          - tell peers to follow you
/followoff                  - tell peers to stop
/movetome                   - tell peers to move to your location
/clickit                    - click a "door" object to zone
/rtz                        - run to zone. face zoneline and run /rtz to instruct bots to run forward in your direction
/circleme                   - line up peers in a circle around you

/shrinkgroup                - shrink group members using shrink spells/clickies
/shrinkall                  - tell all to shrink their groups
```


## Porting
```
/gate                       - tell peer to cast the Gate spell
/teleportbind               - WIZ: port group to bind point using "Teleport Bind" AA
/secondaryrecall            - WIZ/DRU: port to secondary bind
/aetl                       - WIZ: cast AE TL spell
/cohgroup                   - MAG: summon their group with Call of the Hero
/bindgroup, /bindall        - binds group members using Bind Affinity
```


## Inventory management
```
/restock                    - tell peers to restock food & drink from nearby merchant
/findslot <name> <filter>   - reports equipped inventory slot (eg /findslot face /only|plate chain)
/fdi <name> <filter>        - find item by partial name and optional filter (eg /fdi crystal /only|ROG)
/fmi <name> <filter>        - find missing item by item name (all peers who lack an item)
/fmid <id>                  - find missing item by item ID (eg. for 'Shard of Dark Matter')
/listclickies               - lists every clickie on current toon
/reportclickies <filter>    - report detected auto clickes on current toon
```


## Group and Raid management
```
/recallgroup <name>         - recalls a group/raid formation
/disbandall                 - disband all peers from group/raids
```


## Corpse recovery
```
/gathercorpses              - summon nearby corpses into a pile
/naked                      - reports naked peers
/rezit                      - rez target
/aerez                      - perform ae rez
/lootmycorpse               - loot your corpse
/lootallcorpses             - tell peers to loot their corpse
/usecorpsesummoner          - summon corpse in guild lobby
```


## Cures
```
/rc                         - use radiant cure
/counters                   - report debuff counters
```


## Spells and songs
```
/medon, /medoff             - toggle auto med

/dpw                        - MAG: distribute pet weapons

/playmelody <name>          - BRD: play specific song set. default name is "general"
/playmelody off             - BRD: stop melodies

/wordheal                   - CLR: cast word heal (group heal with cure effect)

/scribe <maxLevel>          - scribes all spells in inventory, or purchases all spells you miss from open merchant up to maxLevel
```

## Looting
```
/looton, /lootoff           - toggle looting (non-persistent, use peer setting `loot = true` to make it permanent)
/doloot                     - manually trigger autoloot on this peer
/setdestroyitem             - mark item on cursor for auto-destroy
/setsellitem                - mark item on cursor for auto-sell
/dosell                     - auto sell to nearby vendor

/banker                     - summons a banker (if possible)
/autobank, /bankall         - autobanks loot listed in Tradeskills.ini
/autochange, /changeall     - change currencies at banker
/sort, /sortall             - sorts loot listed in Tradeskills.ini (move between peers)
```


## Leveling
```
/plon <pct>, /ploff         - toggle PL mode

/train <skill>              - train skill [language, begging, alcohol, spells, songs, hide, feign]
```



## Exiting
```
/exitme, /exitall           - instantly exit
/campall                    - camp all to desktop
```

## Tradeskills
```
/combineit                  - tradeskill: autocombine (uses new tradeskill window)
```


## Reports
```
/gotflag                    - reports peers who got character flag
/noflag                     - reports peers who did not get character flag

/mana                       - report mana %
/weight                     - report current weight
/food                       - report food & drink status (also see `/restock`)
/coins                      - reports coin on all peers
/languages                  - report language skills for all peers

/wornaugs                   - reports all worn augs and total hp/mana/endurance/ac

/factions                   - report faction status. currently only tracks Dranik Loyalists max ally (oow t2 armor)
/factionsall                - tell all peers to report faction

/missingskills              - report untrained skills
/missingspells <expac>      - report missing spells (total or by expansion)

/mgbready                   - reports if MGB is ready to use
/count                      - report peer status (out of range or not in zone)

/bonusxpactive              - report status on Lesson of the Devoted / XP potions
/bonusxpready               - reports who is ready to use bonus XP abilities (veteran AA or potions)

/tongues                    - reports quest status for GoD Discord Skin Samples
/coaaugs                    - reports missing CoA auguments
/lucidshards                - reports missing Lucid shards

/listtasks                  - lists all active tasks
/hastask <name>
```
