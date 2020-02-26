## Getting started

For send event you can send it directly to object or to ZHitman3 instance.

**Example:**

```
auto eventId = engineDB->getEvent("MSG_GIVEALLITEMS", 0, "ReHitman\\ReHitman.CXX", 0);
hitman3->sendEvent(eventId, 0, 0);
```

## List of reversed and available events

* msg_DisableControls - the player will ignore keyboard and mouse input (mouse input will be locked later)
* msg_EnableControls - unlock player controls and movement. 
* MSG_GIVEALLITEMS - gives all available items in the game to player's inventory (can crash sometimes, the unstable thing inside the game)