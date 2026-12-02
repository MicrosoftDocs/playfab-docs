---
author: jasonsandlin
title: "PFGameSaveUICallbacks"
description: "UI callbacks for game save operations."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 09/08/2026
---

# PFGameSaveUICallbacks  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfgamesavefilesui/structs/pfgamesaveuicallbacks)

UI callbacks for game save operations.  

## Syntax  
  
```cpp
typedef struct PFGameSaveUICallbacks {  
    PFGameSaveFilesUiProgressCallback* progressCallback;  
    void* progressContext;  
    PFGameSaveFilesUiSyncFailedCallback* syncFailedCallback;  
    void* syncFailedContext;  
    PFGameSaveFilesUiActiveDeviceContentionCallback* activeDeviceContentionCallback;  
    void* activeDeviceContentionContext;  
    PFGameSaveFilesUiConflictCallback* conflictCallback;  
    void* conflictContext;  
    PFGameSaveFilesUiOutOfStorageCallback* outOfStorageCallback;  
    void* outOfStorageContext;  
} PFGameSaveUICallbacks;  
```
  
### Members  
  
**`progressCallback`** &nbsp; PFGameSaveFilesUiProgressCallback*  
  
Optional callback for upload and download progress.
  
**`progressContext`** &nbsp; void*  
  
Context to pass to the progressCallback.
  
**`syncFailedCallback`** &nbsp; PFGameSaveFilesUiSyncFailedCallback*  
  
Optional callback for sync failure.
  
**`syncFailedContext`** &nbsp; void*  
  
Context to pass to the syncFailedCallback.
  
**`activeDeviceContentionCallback`** &nbsp; PFGameSaveFilesUiActiveDeviceContentionCallback*  
  
Optional callback for active device contention
  
**`activeDeviceContentionContext`** &nbsp; void*  
  
Context to pass to the activeDeviceContentionCallback.
  
**`conflictCallback`** &nbsp; PFGameSaveFilesUiConflictCallback*  
  
Optional callback for conflict between local and remote save data.
  
**`conflictContext`** &nbsp; void*  
  
Context to pass to the conflictCallback.
  
**`outOfStorageCallback`** &nbsp; PFGameSaveFilesUiOutOfStorageCallback*  
  
Optional callback for out of local storage.
  
**`outOfStorageContext`** &nbsp; void*  
  
Context to pass to the outOfStorageCallback.
  
  
## Requirements  
  
**Header:** PFGameSaveFilesUi.h
  
## See also  
[PFGameSaveFilesUi members](../pfgamesavefilesui_members.md)  

  
  
