| Offset \(HEX\) | Type                         | Name                         | Value  |
|----------------|------------------------------|------------------------------|--------|
| 010            | int32\_t                     | m\_uiFlags                   | 0x100  |
| 024            | int32\_t                     | m\_uiMapState                | 0x1000 |
| 034            | ZPostFilterCollectionEvent\* | m\_postFilterCollectionEvent |        |
| 038            | ZPostFilterEvent\*           | m\_postFilterEvent           |        |
| 03C            | ZPostFilterSetEvent\*        | m\_postFilterSetEvent        |        |
| 05C            | ZHM3InventoryMenu\*          | m\_inventoryMenu             |        |
| 07C            | ZWINPIC\*                    | m\_pic0000                   |        |
| 120            | ZOSD\*                       | m\_osd                       |        |
| 134            | int32\_t                     | m\_isWeaponShowed            |        |
| 158            | ZCAMERA\*                    | m\_camera                    |        |
| 15C            | ZHM3CameraClass\*            | m\_cameraClass               |        |
| 1BC            | ZWeaponDisplay\*             | m\_weaponDisplay             |        |
| 1C4            | int32\_t                     | m\_iconClassId               |        |
| 1D8            | ZInfoDisplay\*               | m\_infoDisplay               |        |
| 2CC            | ZCheatMenu\*                 | m\_cheatMenu                 |        |
| 2E0            | ZPickupMenu\*                | m\_pickupMenu                |        |
| 2F4            | ZDropDisplay\*               | m\_dropDisplay               |        |
| 308            | ZActionMenu\*                | m\_actionMenu                |        |
| 31C            | ZContainerMenu\*             | m\_containerMenu             |        |
