---
author: jasonsandlin
title: "PFAccountManagementGetTitlePlayersFromXboxLiveIDsAsync"
description: "Retrieves the title player accounts associated with the given XUIDs."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 09/08/2026
---

# PFAccountManagementGetTitlePlayersFromXboxLiveIDsAsync  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfaccountmanagement/functions/pfaccountmanagementgettitleplayersfromxboxliveidsasync)

Retrieves the title player accounts associated with the given XUIDs.  

## Syntax  
  
```cpp
HRESULT PFAccountManagementGetTitlePlayersFromXboxLiveIDsAsync(  
    PFEntityHandle entityHandle,  
    const PFAccountManagementGetTitlePlayersFromXboxLiveIDsRequest* request,  
    XAsyncBlock* async  
)  
```  
  
### Parameters  
  
**`entityHandle`** &nbsp; PFEntityHandle  
  
PFEntityHandle to use for authentication.  
  
**`request`** &nbsp; [PFAccountManagementGetTitlePlayersFromXboxLiveIDsRequest*](../../pfaccountmanagementtypes/structs/pfaccountmanagementgettitleplayersfromxboxliveidsrequest.md)  
  
Populated request object.  
  
**`async`** &nbsp; XAsyncBlock*  
*_Inout_*  
  
XAsyncBlock for the async operation.  
  
  
### Return value
Type: HRESULT
  
Result code for this API operation.
  
## Remarks  
  
This API is available on all platforms. Given a collection of XBOX IDs (XUIDs), returns all title player accounts. When the asynchronous task is complete, call [PFAccountManagementGetTitlePlayersFromXboxLiveIDsGetResultSize](pfaccountmanagementgettitleplayersfromxboxliveidsgetresultsize.md) and [PFAccountManagementGetTitlePlayersFromXboxLiveIDsGetResult](pfaccountmanagementgettitleplayersfromxboxliveidsgetresult.md) to get the result.
  
## Requirements  
  
**Header:** PFAccountManagement.h
  
## See also  
[PFAccountManagement members](../pfaccountmanagement_members.md)  

  
  
