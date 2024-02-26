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
InputHandlers are the way in which a Gun turns player inputs into actions that the gun should perform. A handler should take a player input, such as "Fire1" (key mapping is handled for you) and give a list of potential actions to perform. This allows the handler to specify how attachment actions get included in the calculation (if at all) and to define things like "pressing Fire1 while empty will automatically initiate a reload".\
This is a JSON array of JSON objects, each one being referred to as an InputHandler.\
An InputHandler has the following elements:
* `inputType`: Which input triggers this handler?
* `nodes`: A JSON array of the InputHandlerNode objects that tell us what to do with the input. These are evaluated from top to bottom in order.
### InputHandlerNode
* `actionGroupToTrigger`: Which action group?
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
    ]
```

