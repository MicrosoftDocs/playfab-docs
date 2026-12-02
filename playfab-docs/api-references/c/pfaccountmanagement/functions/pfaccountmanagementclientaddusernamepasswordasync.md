---
author: jasonsandlin
title: "PFAccountManagementClientAddUsernamePasswordAsync"
description: "Adds playfab username/password auth to an existing account created via an anonymous auth method, e.g. automatic device ID login."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 09/08/2026
---

# PFAccountManagementClientAddUsernamePasswordAsync  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfaccountmanagement/functions/pfaccountmanagementclientaddusernamepasswordasync)

Adds playfab username/password auth to an existing account created via an anonymous auth method, e.g. automatic device ID login.  

## Syntax  
  
```cpp
HRESULT PFAccountManagementClientAddUsernamePasswordAsync(  
    PFEntityHandle entityHandle,  
    const PFAccountManagementAddUsernamePasswordRequest* request,  
    XAsyncBlock* async  
)  
```  
  
### Parameters  
  
**`entityHandle`** &nbsp; PFEntityHandle  
  
PFEntityHandle to use for authentication.  
  
**`request`** &nbsp; [PFAccountManagementAddUsernamePasswordRequest*](../../pfaccountmanagementtypes/structs/pfaccountmanagementaddusernamepasswordrequest.md)  
  
Populated request object.  
  
**`async`** &nbsp; XAsyncBlock*  
*_Inout_*  
  
XAsyncBlock for the async operation.  
  
  
### Return value
Type: HRESULT
  
Result code for this API operation.
  
## Remarks  
  
This API is available on Linux and macOS. See also ClientLoginWithEmailAddressAsync, ClientLoginWithPlayFabAsync. When the asynchronous task is complete, call [PFAccountManagementClientAddUsernamePasswordGetResultSize](pfaccountmanagementclientaddusernamepasswordgetresultsize.md) and [PFAccountManagementClientAddUsernamePasswordGetResult](pfaccountmanagementclientaddusernamepasswordgetresult.md) to get the result.
  
## Requirements  
  
**Header:** PFAccountManagement.h
  
## See also  
[PFAccountManagement members](../pfaccountmanagement_members.md)  

  
  
