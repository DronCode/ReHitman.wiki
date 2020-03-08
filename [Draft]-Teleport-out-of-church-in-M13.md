Another writeup about how to manipulate game objects in runtime. 

**Code:**
```
if (ImGui::Button("Teleport podium to out of room"))
{
    auto ccom = ioi::hm3::getCCOMObjectFromEngineDB(engineDB);
    if (!ccom)
        return;
    
    std::uintptr_t table = 0;
    ccom->getSTDOBJEntityIdByName("M13Table", &table);
    if (!table)
        return;

    auto tableSTD = ioi::hm3::getSTDOBJById(table);
    if (!tableSTD)
        return;

    tableSTD->m_entityLocation->position.x = -2600.f;
}
```

_It works only for M13 mission (Requiem)!_