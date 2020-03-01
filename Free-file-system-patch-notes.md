## Introduction

In a future release, we will have a free file loader. 

What is it? This is an opportunity to load game files from a pure file system, not from ZIP.

**NOTE**: It works only for compressed files. Other files will be loaded from an old path (will be fixed in the future).

## Directory Structure Agreement

All unpacked files should be located in the folder **UnpackedScenes**

Format is `{GameFolder}/UnpackedScenes/{Mission}/{PackName}`

Example (M13): `UnpackedScenes/M13/M13_main` for **M13_main.ZIP**
Example (M13): `UnpackedScenes/M13/Loader_Sequence` for **Loader_Sequence.ZIP** 

And full path to **Loader_Sequence.GMS** (M13) will be `UnpackedScenes/M13/Loader_Sequence/Scenes/M13/Loader_Sequence.GMS`

**Be careful:** if a file will not be found it will be taken from original ZIP (notification about that will be in dev console).