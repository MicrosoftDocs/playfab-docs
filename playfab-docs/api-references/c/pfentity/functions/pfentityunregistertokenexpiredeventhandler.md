---
author: jasonsandlin
title: "PFEntityUnregisterTokenExpiredEventHandler"
description: "Unregisters a previously registered callback."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFEntityUnregisterTokenExpiredEventHandler  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfentity/functions/pfentityunregistertokenexpiredeventhandler)

Unregisters a previously registered callback.  

## Syntax  
  
```cpp
void PFEntityUnregisterTokenExpiredEventHandler(  
    PFRegistrationToken token  
)  
```  
  
### Parameters  
  
**`token`** &nbsp; PFRegistrationToken  
  
The token returned from PFEntityRegisterTokenExpiredEventHandler.  
  
  
### Return value
Type: void
  

  
  
## Requirements  
  
**Header:** PFEntity.h
  
## See also  
[PFEntity members](../pfentity_members.md)  

  
  
