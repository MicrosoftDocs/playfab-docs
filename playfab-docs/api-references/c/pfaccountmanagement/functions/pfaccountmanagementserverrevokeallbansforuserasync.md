---
author: jasonsandlin
title: "PFAccountManagementServerRevokeAllBansForUserAsync"
description: "Revoke all active bans for a user."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFAccountManagementServerRevokeAllBansForUserAsync  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfaccountmanagement/functions/pfaccountmanagementserverrevokeallbansforuserasync)

Revoke all active bans for a user.  

## Syntax  
  
```cpp
HRESULT PFAccountManagementServerRevokeAllBansForUserAsync(  
    PFEntityHandle titleEntityHandle,  
    const PFAccountManagementRevokeAllBansForUserRequest* request,  
    XAsyncBlock* async  
)  
```  
  
### Parameters  
  
**`titleEntityHandle`** &nbsp; PFEntityHandle  
  
PFEntityHandle for a title Entity obtained using PFAuthenticationGetEntityWithSecretKeyAsync.  
  
**`request`** &nbsp; [PFAccountManagementRevokeAllBansForUserRequest*](../../pfaccountmanagementtypes/structs/pfaccountmanagementrevokeallbansforuserrequest.md)  
  
Populated request object.  
  
**`async`** &nbsp; XAsyncBlock*  
*_Inout_*  
  
XAsyncBlock for the async operation.  
  
  
### Return value
Type: HRESULT
  
Result code for this API operation.
  
## Remarks  
  
This API is available on Win32, Linux, and macOS. Setting the active state of all non-expired bans for a user to Inactive. Expired bans with an Active state will be ignored, however. Returns information about applied updates only. See also ServerBanUsersAsync, ServerGetUserBansAsync, ServerRevokeBansAsync, ServerUpdateBansAsync. When the asynchronous task is complete, call [PFAccountManagementServerRevokeAllBansForUserGetResultSize](pfaccountmanagementserverrevokeallbansforusergetresultsize.md) and [PFAccountManagementServerRevokeAllBansForUserGetResult](pfaccountmanagementserverrevokeallbansforusergetresult.md) to get the result.
  
## Requirements  
  
**Header:** PFAccountManagement.h
  
## See also  
[PFAccountManagement members](../pfaccountmanagement_members.md)  

  
  
