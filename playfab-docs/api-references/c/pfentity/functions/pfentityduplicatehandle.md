---
author: jasonsandlin
title: "PFEntityDuplicateHandle"
description: "Duplicates a PFEntityHandle."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFEntityDuplicateHandle  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfentity/functions/pfentityduplicatehandle)

Duplicates a PFEntityHandle.  

## Syntax  
  
```cpp
HRESULT PFEntityDuplicateHandle(  
    PFEntityHandle entityHandle,  
    PFEntityHandle* duplicatedEntityHandle  
)  
```  
  
### Parameters  
  
**`entityHandle`** &nbsp; PFEntityHandle  
  
Entity handle to duplicate.  
  
**`duplicatedEntityHandle`** &nbsp; PFEntityHandle*  
*output*  
  
The duplicated handle.  
  
  
### Return value
Type: HRESULT
  
Result code for this API operation.
  
## Remarks  
  
Both the duplicated handle and the original handle need to be closed with PFEntityCloseHandle when they are no longer needed.
  
## Requirements  
  
**Header:** PFEntity.h
  
## See also  
[PFEntity members](../pfentity_members.md)  

  
  
