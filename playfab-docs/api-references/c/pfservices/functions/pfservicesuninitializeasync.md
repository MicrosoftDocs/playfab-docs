---
author: jasonsandlin
title: "PFServicesUninitializeAsync"
description: "Cleanup PlayFab Services global state."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFServicesUninitializeAsync  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfservices/functions/pfservicesuninitializeasync)

Cleanup PlayFab Services global state.  

## Syntax  
  
```cpp
HRESULT PFServicesUninitializeAsync(  
    XAsyncBlock* async  
)  
```  
  
### Parameters  
  
**`async`** &nbsp; XAsyncBlock*  
  
XAsyncBlock for the async operation.  
  
  
### Return value
Type: HRESULT
  
Result code for this API operation.
  
## Remarks  
  
This will internally call PFUninitializeAsync() if PFServicesInitialize() needed to call PFInitialize() interally. Asynchronous result returned via XAsyncGetStatus.
  
## Requirements  
  
**Header:** PFServices.h
  
## See also  
[PFServices members](../pfservices_members.md)  

  
  
