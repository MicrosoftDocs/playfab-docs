---
author: jasonsandlin
title: "PFEntityTokenRefreshedEventHandler"
description: "A handler invoked every time an Entity is automatically re-authenticated, thus obtaining a new EntityToken. An entity will be automatically re-authenticated prior to its EntityToken expiring."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFEntityTokenRefreshedEventHandler  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfentity/functions/pfentitytokenrefreshedeventhandler)

A handler invoked every time an Entity is automatically re-authenticated, thus obtaining a new EntityToken. An entity will be automatically re-authenticated prior to its EntityToken expiring.  

## Syntax  
  
```cpp
void PFEntityTokenRefreshedEventHandler(  
    void* context,  
    const PFEntityKey* entityKey,  
    const PFEntityToken* newToken  
)  
```  
  
### Parameters  
  
**`context`** &nbsp; void*  
  
Optional context pointer to data used by the event handler.  
  
**`entityKey`** &nbsp; [PFEntityKey*](../../pftypes/structs/pfentitykey-c.md)  
  
The EntityKey for the Entity whose EntityToken expired.  
  
**`newToken`** &nbsp; [PFEntityToken*](../structs/pfentitytoken.md)  
  
The new token for the refreshed entity.  
  
  
### Return value
Type: void
  

  
  
## Requirements  
  
**Header:** PFEntity.h
  
## See also  
[PFEntity members](../pfentity_members.md)  

  
  
