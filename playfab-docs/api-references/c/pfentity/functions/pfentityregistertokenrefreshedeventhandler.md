---
author: jasonsandlin
title: "PFEntityRegisterTokenRefreshedEventHandler"
description: "Register a handler for EntityToken refreshed events."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 09/08/2026
---

# PFEntityRegisterTokenRefreshedEventHandler  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfentity/functions/pfentityregistertokenrefreshedeventhandler)

Register a handler for EntityToken refreshed events.  

## Syntax  
  
```cpp
HRESULT PFEntityRegisterTokenRefreshedEventHandler(  
    XTaskQueueHandle queue,  
    void* context,  
    PFEntityTokenRefreshedEventHandler* handler,  
    PFRegistrationToken* token  
)  
```  
  
### Parameters  
  
**`queue`** &nbsp; XTaskQueueHandle  
*optional*  
  
The async queue the callback should be invoked on.  
  
**`context`** &nbsp; void*  
*optional*  
  
Optional pointer to data used by the callback.  
  
**`handler`** &nbsp; PFEntityTokenRefreshedEventHandler*  
  
TBD    
  
**`token`** &nbsp; PFRegistrationToken*  
*output*  
  
The token for unregistering the callback.  
  
  
### Return value
Type: HRESULT
  
Result code for this API operation.
  
  
## Requirements  
  
**Header:** PFEntity.h
  
## See also  
[PFEntity members](../pfentity_members.md)  

  
  
