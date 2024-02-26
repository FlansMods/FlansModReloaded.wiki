# How to Create Content - Guns
As with all FM:R content, the files are written in Json
"Guns" are actually more versatile than you would think. They can have a completely custom set of actions on primary and secondary, including repair tools and vanilla block harvesting actions.
See [Vender's Game Gun Definitions](https://github.com/FlansMods/FlansModReloaded/tree/1.20/src/main/resources/data/flansvendersgame/guns) for some practical examples.

## Item Settings
See [Shared Elements](https://github.com/FlansMods/FlansModReloaded/wiki/How-to-Create-Content-%E2%80%90-Basics#itemsettings)\
Note that Guns can only stack to 1.

## Paints
See [Paints](https://github.com/FlansMods/FlansModReloaded/wiki/How-to-Create-Content-%E2%80%90-Basics#paintjobs)

## Input Handlers
```
    "inputHandlers": [
        {
            "inputType": "Fire1",
            "nodes": [
                {
                    "actionGroupToTrigger": "primary_fire",
                    "modalCheck": "",
                    "canTriggerWhileReloading": false,
                    "deferToAttachment": false,
                    "attachmentType": "Generic",
                    "attachmentIndex": 0,
                    "andContinueEvaluating": false
                },
                {
                    "actionGroupToTrigger": "reload_primary_start",
                    "modalCheck": "",
                    "canTriggerWhileReloading": false,
                    "deferToAttachment": false,
                    "attachmentType": "Generic",
                    "attachmentIndex": 0,
                    "andContinueEvaluating": false
                }
            ]
        }
```

