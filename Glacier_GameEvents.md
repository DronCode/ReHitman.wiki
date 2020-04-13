## Getting started

For send event you can send it directly to object or to ZHitman3 instance.

**Example:**

```
auto eventId = engineDB->getEvent("MSG_GIVEALLITEMS", 0, "ReHitman\\ReHitman.CXX", 0);
hitman3->sendEvent(eventId, 0, 0);
```

## List of reversed and available events

* MSG_ACTIVATEFIREWORKGROUP
* MSG_ACTIVATEPIANOWIRE
* MSG_ACTIVE
* MSG_ADDITEMTOINVENTORY - works. See docs for details 🔨 
* MSG_ADDOBSERVER
* MSG_ADDTOINVENTORYSELECTION
* MSG_CALCMATS
* MSG_CANMOVE
* MSG_CANPICKUPITEM
* MSG_CHANGECLOTHES
* MSG_CHANGEMESH
* MSG_CHANGENORMALCLOTH
* MSG_CHANGENUDE
* MSG_CHOICEMADE
* MSG_CONNECTCUI
* MSG_CUILOCK
* MSG_CUIUNLOCK
* MSG_DAMAGE - send damage to actor (hitman3->{+0x128}(&_someIntVar, _actor, _item)). **not tested yet**
* MSG_DEACTIVATEPIANOWIRE
* MSG_DELETEOBJECT
* MSG_DESTROYDRAG
* MSG_DETERMINELNKOBJLOC
* MSG_DIALOGPLAYING - Used in ZHM3DialogControl::ctor as initializer
* MSG_DISABLECONTROLS - the player will ignore keyboard and mouse input (mouse input will be locked later)
* MSG_DISCONNECTCUI
* MSG_DISPINFO
* MSG_DISPLAYINFO
* MSG_DISPWARNING
* MSG_DOORCLOSED
* MSG_DRAGEND
* MSG_DRAGSTART
* MSG_DROPITEM (requires "rItem" variable, where it should be passed I don't know 🌵 )
* MSG_EDITORCALCTABLE
* MSG_ELEVATOR_LOCATION
* MSG_ELEVATOR_MOVING
* MSG_ENABLECONTINUE
* MSG_ENABLECONTROLS - unlock player controls and movement. 
* MSG_ENABLEINFODISPLAY
* MSG_ENTERITEMRANGE
* MSG_FORCEVISIBLE
* MSG_GETAVAILABLESTATES
* MSG_GETINVENTORYLIST - ?
* MSG_GETINVENTORYLIST2 - ? 
* MSG_GETINVENTORYLISTPTR - Works. More details in this doc
* MSG_GETMATPOSFRAMENR
* MSG_GIVEALLITEMS - gives all available items in the game to player's inventory (can crash sometimes, the unstable thing inside the game)
* MSG_GIVEITEM
* MSG_INSTANTDEATH
* MSG_INVENTORYSETACTIVELEFT
* MSG_INVENTORYSETACTIVERIGHT
* MSG_INVERTORYSETACTIVELEFT
* MSG_ITEMGETANIMNAME
* MSG_ITEMSETSTATE
* MSG_ITEMSTATECREATE
* MSG_LEAVEITEMRANGE
* MSG_LNKOBJOUTOFCUTSEQ
* MSG_LOCKDOOR - Works! Just use `hitman3->sendEventWithSTDOBJ(door->m_doorSTD, ev, 0) // (hitman3 + 0x128)`
* MSG_MOVEMODIFY
* MSG_NOTIFYDUPLICATEGEOM
* MSG_NOTIFYZSHOTACTIVATEGEOM
* MSG_NOTIFYZSHOTACTIVCATEGEOM
* MSG_OPENBOXES
* MSG_OPERATEOBJECT
* MSG_PEEKHOLEREQUEST
* MSG_PICKLOCKDOORUNLOCKED
* MSG_PICKLOCKPROGESSRESET
* MSG_PICKLOCKREQUEST
* MSG_PICKLOCKSTART
* MSG_PICKLOCKSTOP
* MSG_PICKUPITEM
* MSG_REGISTERKEYCARDREADER
* MSG_RELOADWEAPON
* MSG_REMOVEALLFROMINVENTORY
* MSG_REMOVEFROMINVENTORYSELECTION
* MSG_REMOVEITEMFROMINVENTORY - Works partially. See doc for details.
* MSG_REMOVEOBSERVER
* MSG_REMOVEWEAPONSFROMINVENTORY
* MSG_REQUESTGRAYING
* MSG_REQUESTKEYHOLEPOS
* MSG_RESETCAMTOBESTPOS
* MSG_SEERDEL
* MSG_SETARMORPOINTS
* MSG_SETITEM
* MSG_SETLOCKABILITY
* MSG_SHOWCHEATMENU
* MSG_SOUNDEVENT
* MSG_SOUNDMETASTREAMREADY
* MSG_SOUNDNOTIFYSTARTED
* MSG_STARTANIMATION
* MSG_STOPANIMATION
* MSG_UNLOCKDOOR - Works! Just use `hitman3->sendEventWithSTDOBJ(door->m_doorSTD, ev, 0) // (hitman3 + 0x128)`
* MSG_UPDATEITEMINFO - Used in `ZPlayer` class in function at 0x00528480. `ZHitman3` class was derived from `ZPlayer`. `hitman3->{+0x124}(osd, ev, 0)` (need to test it!)
* MSG_USEITEM
* MSG_USEKEYCARD
* MSG_USESWITCH
* HitmanAboutToDie - Works! Apply red 'death' filter to screen. Just use  `auto ev = engineDB->getEvent("HitmanAboutToDie", 0, __FILE__, 0); hitman3->sendEvent(ev, 0, 0);`
* HM3ExplodeBomb - Explode bomd (hitman3->{+12C})(int itemId, int ev)
* HM3ExplodeBombNoDelay - Explode bomd without delay (hitman3->{+12C})(int itemId, int ev)
* Ready - Unknown event. Used in ZHM3DialogControl::ctor aka `sub_6453B0` and stored into `word_9B13C0`

### MSG_DROPITEM write up

if none arguments passed crashes at 
```
.text:0051E04E mov     eax, [edi]
.text:0051E050 push    offset aRitem                   ; "rItem"
```

attempt to get "rItem" variable from somewhere ...

```
(*(void (__thiscall **)(_DWORD *, const char *, int *))(*a4 + 0x7C))(a4, "rItem", &v40); < a4 is nullptr, also a4 is last //argument (#3, except pThis)
//member of ZLNKWHANDS
```

### MSG_GETINVENTORYLISTPTR

It works. Usage:
```
int pResult = 0;
auto ev = engineDB->getEvent("MSG_GETINVENTORYLISTPTR", 0, "ReHitman.cpp", 0);
hitman3->sendEventWithSTDOBJ(reinterpret_cast<ioi::ZSTDOBJ*>(hitman3), ev, &pResult);

if (pResult)
{
    ioi::REFTAB32* pRefTab = reinterpret_cast<ioi::REFTAB32*>(pResult);
    for (int i = 0; i < pRefTab->m_itemsCount; i++)
    {
        std::intptr_t* item = ioi::get<std::intptr_t>(pRefTab, i);
    }
} else {
// Nothing to do here 🌵 
}
```

### MSG_REMOVEITEMFROMINVENTORY

It works. Usage:
```
auto ev = engineDB->getEvent("MSG_REMOVEITEMFROMINVENTORY", 0, "ReHitman.cxx", 0);
hitman3->sendEvent(ev, (int)itemId, 0);
```

But it works only for first item. I don't know why.


### MSG_ADDITEMTOINVENTORY

It works. Usage:
```
auto ev = engineDB->getEvent("MSG_ADDITEMTOINVENTORY", 0, __FILE__, 931);
hitman3->sendEvent(ev, reinterpret_cast<int*>(itemId), 0);
```