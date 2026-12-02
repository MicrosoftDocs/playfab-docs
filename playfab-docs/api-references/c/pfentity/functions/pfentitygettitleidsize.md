---
author: jasonsandlin
title: "PFEntityGetTitleIdSize"
description: "Gets the size of the buffer needed to hold the titleId string from an entity handle."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 09/08/2026
---

# PFEntityGetTitleIdSize  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfentity/functions/pfentitygettitleidsize)

Gets the size of the buffer needed to hold the titleId string from an entity handle.  

## Syntax  
  
```cpp
HRESULT PFEntityGetTitleIdSize(  
    PFEntityHandle entityHandle,  
    size_t* titleIdSize  
)  
```  
  
### Parameters  
  
**`entityHandle`** &nbsp; PFEntityHandle  
  
PFEntityHandle returned from a auth call.  
  
**`titleIdSize`** &nbsp; size_t*  
*output*  
  
TBD    
  
  
### Return value
Type: HRESULT
  
Result code for this API operation.
  
  
## Requirements  
  
**Header:** PFEntity.h
  
## See also  
[PFEntity members](../pfentity_members.md)  

  
  
