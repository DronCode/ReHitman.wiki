Fields (all offsets in HEX)
* +010 - int32_t m_uiFlags (available value 0x100 - Inventory showing)
* +024 - int32_t m_uiMapState (0x1000 - showed)
* +034 - ZPostFilterCollectionEvent* m_postFilterCollectionEvent
* +038 - ZPostFilterEvent* m_postFilterEvent
* +03C - ZPostFilterSetEvent* m_postFilterSetEvent
* +05C - ZHM3InventoryMenu* m_inventoryMenu
* +07C - ZWINPIC* m_pic0000
* +120 - ZOSD* m_osd
* +134 - int32_t m_isWeaponShowed
* +158 - ZCAMERA* m_camera
* +15C - ZHM3CameraClass* m_cameraClass
* +1BC - ZWeaponDisplay* m_weaponDisplay
* +1C4 - int32_t m_iconClassId
  * 0x02 - has any icon
  * 0x09 - fiber wire or other "hands" weapon
  * 0x0A - coin
  * 0x18 - no gun
* +1D8 - ZInfoDisplay* m_infoDisplay
* +2CC - ZCheatMenu* m_cheatMenu
* +2E0 - ZPickupMenu* m_pickupMenu
* +2F4 - ZDropDisplay* m_dropDisplay
* +308 - ZActionMenu* m_actionMenu
* +31C - ZContainerMenu* m_containerMenu (I don't know what is it)