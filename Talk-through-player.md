**NOTE**: This is write up, not complete code (but it works)

Code:

```
const char* pResourcePath = "M13/Oneliners/WheelchairGuyFedIntoCremator/M13_WGFIC_01WG"; //secret dialogue between 47 and wheelchair guy in M13

auto gameData = ioi::hm3::getGlacierInterface<ioi::hm3::ZHM3GameData>(ioi::hm3::GameData);
auto sysInterface = ioi::hm3::getGlacierInterface<ioi::hm3::ZSysInterfaceWintel>(ioi::hm3::SysInterface);
auto engineDB = sysInterface->m_engineDataBase;
auto hitman3 = gameData->m_Hitman3;

const int getResourceFromCollection_FuncPtr = 0x004652C0;
const int attachResourceToEntity_FuncPtr = 0x00464F10;
const int playVoiceForEntity_FuncPtr = 0x0051F620;
const char* pResourcePath = "M13/Oneliners/WheelchairGuyFedIntoCremator/M13_WGFIC_01WG";
ioi::hm3::ResourceCollection* pResourceCollection = engineDB->m_resourceCollection;
static int pResource = 0;

__asm {
    // --- load ---
    lea ecx, [pResource]
    push ecx
    mov ecx, [pResourceCollection]
    push pResourcePath
    call getResourceFromCollection_FuncPtr
    // --- use ---
    lea ecx, [pResource]
    call attachResourceToEntity_FuncPtr
    // --- last ---
    push 0
    push eax
    mov ecx, hitman3
    call playVoiceForEntity_FuncPtr
    // --- cleanup ---
    mov pResource, 0
}
```

**About static variable:** when I'm trying to call the first function with local variable (located on the stack) stack corrupts. I don't know why, but with a static variable, it working well.

_Also, it works with any actor (just place into ecx pointer to ZHM3Actor instead ZHitman3)._