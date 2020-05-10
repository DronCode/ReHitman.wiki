Force update model view 
-----------------------

From `bool __thiscall ZHM3Actor::changeNormalCloth(ZHM3Actor *this)` at 0x00633830

```
renderDrawD3D = ZRenderD3D::getRenderDraw();
      LOBYTE(v3) = (*(int (__thiscall **)(int, ZEntityLocator *, signed int))(*(_DWORD *)renderDrawD3D + 0x68))(
                     renderDrawD3D,
                     currentActor->m_actorInfo,
                     1);
```