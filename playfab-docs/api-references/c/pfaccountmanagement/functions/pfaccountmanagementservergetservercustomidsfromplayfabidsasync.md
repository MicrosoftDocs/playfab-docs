---
author: jasonsandlin
title: "PFAccountManagementServerGetServerCustomIDsFromPlayFabIDsAsync"
description: "Retrieves the associated PlayFab account identifiers for the given set of server custom identifiers."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFAccountManagementServerGetServerCustomIDsFromPlayFabIDsAsync  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfaccountmanagement/functions/pfaccountmanagementservergetservercustomidsfromplayfabidsasync)

Retrieves the associated PlayFab account identifiers for the given set of server custom identifiers.  

## Syntax  
  
```cpp
HRESULT PFAccountManagementServerGetServerCustomIDsFromPlayFabIDsAsync(  
    PFEntityHandle titleEntityHandle,  
    const PFAccountManagementGetServerCustomIDsFromPlayFabIDsRequest* request,  
    XAsyncBlock* async  
)  
```  
  
### Parameters  
  
**`titleEntityHandle`** &nbsp; PFEntityHandle  
  
PFEntityHandle for a title Entity obtained using PFAuthenticationGetEntityWithSecretKeyAsync.  
  
**`request`** &nbsp; [PFAccountManagementGetServerCustomIDsFromPlayFabIDsRequest*](../../pfaccountmanagementtypes/structs/pfaccountmanagementgetservercustomidsfromplayfabidsrequest.md)  
  
Populated request object.  
  
**`async`** &nbsp; XAsyncBlock*  
*_Inout_*  
  
XAsyncBlock for the async operation.  
  
  
### Return value
Type: HRESULT
  
Result code for this API operation.
  
## Remarks  
  
This API is available on Win32, Linux, and macOS. When the asynchronous task is complete, call [PFAccountManagementServerGetServerCustomIDsFromPlayFabIDsGetResultSize](pfaccountmanagementservergetservercustomidsfromplayfabidsgetresultsize.md) and [PFAccountManagementServerGetServerCustomIDsFromPlayFabIDsGetResult](pfaccountmanagementservergetservercustomidsfromplayfabidsgetresult.md) to get the result.
  
## Requirements  
  
**Header:** PFAccountManagement.h
  
## See also  
[PFAccountManagement members](../pfaccountmanagement_members.md)  

  
  
