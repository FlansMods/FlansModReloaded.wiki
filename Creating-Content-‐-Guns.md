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
* `actionGroupToTrigger`: The key of the ActionGroup you want to trigger
* `modalCheck`: If this is non-empty, the Gun will check if it is in this mode. Otherwise, this node will be skipped.
* `canTriggerWhileReloading`: Do reloads block this? It is somewhat special case because reloads are complicated multi-actions.
* `deferToAttachment`: If true, this node represents us passing the input to the specified attachment. If the attachment is not present, or does not do anything with this input, this node will be skipped.
* `attachmentType`: The attachment type, only used if `deferToAttachment` is set.
* `attachmentIndex`: The attachment index, only used if `deferToAttachment` is set. If you have two attachment slots of one type, this differentiates them.
* `andContinueEvaluating`: If this node does something with the input, should we check the further nodes anyway? If this node was skipped, we proceed anyway.
```
    "inputHandlers": [
        {
            "inputType": "Fire1",
            "nodes": [
                {
                    "canTriggerWhileReloading": false,
                    "deferToAttachment": true,
                    "attachmentType": "Barrel",
                    "attachmentIndex": 0,
                },
                {
                    "actionGroupToTrigger": "safety_click_sound",
                    "modalCheck": "safety:On",
                    "canTriggerWhileReloading": false
                },
                {
                    "actionGroupToTrigger": "primary_fire",
                    "canTriggerWhileReloading": false
                },
                {
                    "actionGroupToTrigger": "reload_primary_start",
                    "canTriggerWhileReloading": false
                }
            ]
        }
    ]
```
**Worked Example**: In the above example JSON, we are responding to the player pressing "Fire1", generally assigned to left mouse.
1. If we have a barrel attachment (index 0 if multiple barrel attachments) AND it has a "Fire1" handler, run that handler. If it exits, we EXIT.
2. Then we check if the gun has its "safety" mode set to "On", and if so, we trigger an action group keyed as "safety_click_sound" and EXIT.
3. Then we try to fire the gun (the "primary_fire" action group might tell us it couldn't start, if we have no bullets loaded for example) and EXIT.
4. Then we try to start a reload. _Note: We only get here if all the previous nodes didn't run._
