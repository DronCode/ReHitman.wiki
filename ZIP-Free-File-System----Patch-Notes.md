# ZIP FREE FREE LOADING

## Introduction

In a future release, we will have a completely freed file loader. 

What is Zip Free File loading? This is an opportunity to load game files from a pure file system, not from ZIP.

**NOTE**: It works only for compressed files. Other files will be loaded from an old path (will be fixed in the future).

## Directory Structure

All unpacked files from zip files should be placed in the folder **UnpackedScenes**

**Format:**

    {GameFolder}/UnpackedScenes/{Mission}/{PackName}

## EXAMPLES:

**MXX_main.ZIP**

    UnpackedScenes/MXX/MXX_main
**Loader_Sequence.ZIP** 

    UnpackedScenes/M13/Loader_Sequence

Full path to **Loader_Sequence.GMS** (MXX) will be `UnpackedScenes/MXX/Loader_Sequence/Scenes/MXX/Loader_Sequence.GMS`

**NOTE:** If a file is not found, it will be taken from the original ZIP (A notification of this, will be printed to the dev console).