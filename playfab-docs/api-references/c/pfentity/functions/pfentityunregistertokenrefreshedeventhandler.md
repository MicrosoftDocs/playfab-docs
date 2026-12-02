---
author: jasonsandlin
title: "PFEntityUnregisterTokenRefreshedEventHandler"
description: "Unregisters a previously registered PFEntityTokenRefreshedCallback."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFEntityUnregisterTokenRefreshedEventHandler  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfentity/functions/pfentityunregistertokenrefreshedeventhandler)

Unregisters a previously registered PFEntityTokenRefreshedCallback.  

## Syntax  
  
```cpp
void PFEntityUnregisterTokenRefreshedEventHandler(  
    PFRegistrationToken token  
)  
```  
  
### Parameters  
  
**`token`** &nbsp; PFRegistrationToken  
  
Registration token from PFEntityRegisterTokenRefreshedCallback.  
  
  
### Return value
Type: void
  
Result code for this API operation.
  
  
## Requirements  
  
**Header:** PFEntity.h
  
## See also  
[PFEntity members](../pfentity_members.md)  

  
  
