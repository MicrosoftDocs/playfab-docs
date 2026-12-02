---
author: jasonsandlin
title: "PFGameSaveFilesInitialize"
description: "Initializes the PlayFab Game Save library instance."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 09/08/2026
---

# PFGameSaveFilesInitialize  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfgamesavefiles/functions/pfgamesavefilesinitialize)

Initializes the PlayFab Game Save library instance.  

## Syntax  
  
```cpp
HRESULT PFGameSaveFilesInitialize(  
    PFGameSaveInitArgs* args  
)  
```  
  
### Parameters  
  
**`args`** &nbsp; [PFGameSaveInitArgs*](../../pfgamesavefilestypes/structs/pfgamesaveinitargs.md)  
  
TBD    
  
  
### Return value
Type: HRESULT
  
Result code for this API operation.
  
## Remarks  
  
This will internally call PFInitialize(nullptr) if it hasn't been called already by the title. If control of PFCore background work is needed, the title should explicitly call PFInitialize and PFUninitialize.
  
## Requirements  
  
**Header:** PFGameSaveFiles.h
  
## See also  
[PFGameSaveFiles members](../pfgamesavefiles_members.md)  

  
  
