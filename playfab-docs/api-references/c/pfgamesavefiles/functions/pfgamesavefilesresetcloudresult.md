---
author: jasonsandlin
title: "PFGameSaveFilesResetCloudResult"
description: "Retrieves the result of a call to PFGameSaveFilesResetCloudAsync."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 09/08/2026
---

# PFGameSaveFilesResetCloudResult  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfgamesavefiles/functions/pfgamesavefilesresetcloudresult)

Retrieves the result of a call to PFGameSaveFilesResetCloudAsync.  

## Syntax  
  
```cpp
HRESULT PFGameSaveFilesResetCloudResult(  
    XAsyncBlock* async  
)  
```  
  
### Parameters  
  
**`async`** &nbsp; XAsyncBlock*  
*_Inout_*  
  
The XAsyncBlock that we pass to PFGameSaveFilesResetCloudAsync.  
  
  
### Return value
Type: HRESULT
  
Result code for this API operation.
  
  
## Requirements  
  
**Header:** PFGameSaveFiles.h
  
## See also  
[PFGameSaveFiles members](../pfgamesavefiles_members.md)  

  
  
