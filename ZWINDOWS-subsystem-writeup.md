Little note about how to get access to ZWINDOWS global instance: 

```
auto ccom = ioi::hm3::getCCOMObjectFromEngineDB(sys->m_engineDataBase);
ccom->getSTDOBJEntityIdByName("MenuZWindows", &menuZWindows);
ZWINDOWS* windows = reinterpret_cast<ZWINDOWS*>(ioi::hm3::getSTDOBJById(menuZWindows));
```