# ZIP FREE FREE SYSTEM

## Introduction

 _In a future release, we will have completely freed the file system._

### What is a Zip Free File System?

This is an opportunity to get away from IO's original engine design of packing the game files into ZIP files. 
Glacier Engine currently uses zlib to read game files, from packed zip files.

### Benefits of a Zip Free File System

	- Lessened load times (No compression).
    - Easier modification for users.
       - Don't have to unzip a something to make a modification to it, then zip it back up, etc, etc.

**NOTE**: This only works for compressed (IO Packed) game files. All other files will be loaded from the old path (This will be fixed in the future).

## Directory Structure.

All extracted zip files should be placed in the folder:

    UnpackedScenes

**Folder Structure:**

    Hitman Blood Money/UnpackedScenes/{Mission Number}/{PackName}
    Hitman Blood Money/UnpackedScenes/{HitmanBloodMoney]
    Hitman Blood Money/UnpackedScenes/{saveandcontinue]

## EXAMPLES:

**MXX_main.ZIP**

    UnpackedScenes/MXX/MXX_main

**Loader_Sequence.ZIP** 

    UnpackedScenes/MXX/Loader_Sequence

Path to **Loader_Sequence.GMS** (MXX):

    UnpackedScenes/MXX/Loader_Sequence/Scenes/MXX/Loader_Sequence.GMS

**NOTE:** If a file is not found, it will be taken from the original ZIP (A notification of this, will be printed to the dev console).