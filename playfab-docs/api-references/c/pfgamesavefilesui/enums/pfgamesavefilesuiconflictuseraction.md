---
author: jasonsandlin
title: "PFGameSaveFilesUiConflictUserAction"
description: "The user action of the PFGameSaveFilesUiConflictCallback."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 09/08/2026
---

# PFGameSaveFilesUiConflictUserAction  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfgamesavefilesui/enums/pfgamesavefilesuiconflictuseraction)

The user action of the PFGameSaveFilesUiConflictCallback.    

## Syntax  
  
```cpp
enum class PFGameSaveFilesUiConflictUserAction  : uint32_t  
{  
    Cancel = 0,  
    TakeLocal,  
    TakeRemote,  
}  
```  
  
## Constants  
  
| Constant | Description |
| --- | --- |
| Cancel | Cancel the current operation. |  
| TakeLocal | Take the local version. |  
| TakeRemote | Take the remote version. |  
  
  
## Requirements  
  
**Header:** PFGameSaveFilesUi.h
  
## See also  
[PFGameSaveFilesUi members](../pfgamesavefilesui_members.md)  

  
  
