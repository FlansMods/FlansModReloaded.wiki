# How to Create Content - Guns
As with all FM:R content, the files are written in Json
"Guns" are actually more versatile than you would think. They can have a completely custom set of actions on primary and secondary, including repair tools and vanilla block harvesting actions.
See [Vender's Game Gun Definitions](https://github.com/FlansMods/FlansModReloaded/tree/1.20/src/main/resources/data/flansvendersgame/guns) for some practical examples.

## Item Settings
`maxStackSize`: The maximum count you can stack this item to. (Should always be 1 for a gun.)
```
    "itemSettings": {
        "maxStackSize": 1,
        "tags": [
            "flansmod:gun",
            "flansvendersgame:hm_craftable"
        ]
    },
```

