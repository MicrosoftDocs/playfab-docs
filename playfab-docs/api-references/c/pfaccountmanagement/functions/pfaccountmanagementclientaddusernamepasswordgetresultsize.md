---
author: jasonsandlin
title: "PFAccountManagementClientAddUsernamePasswordGetResultSize"
description: "Get the size in bytes needed to store the result of a ClientAddUsernamePassword call."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFAccountManagementClientAddUsernamePasswordGetResultSize  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfaccountmanagement/functions/pfaccountmanagementclientaddusernamepasswordgetresultsize)

Get the size in bytes needed to store the result of a ClientAddUsernamePassword call.  

## Syntax  
  
```cpp
HRESULT PFAccountManagementClientAddUsernamePasswordGetResultSize(  
    XAsyncBlock* async,  
    size_t* bufferSize  
)  
```  
  
### Parameters  
  
**`async`** &nbsp; XAsyncBlock*  
*_Inout_*  
  
XAsyncBlock for the async operation.  
  
**`bufferSize`** &nbsp; size_t*  
*output*  
  
The buffer size in bytes required for the result.  
  
  
### Return value
Type: HRESULT
  
Result code for this API operation. If the service call is unsuccessful, the result will be E_PF_ACCOUNT_ALREADY_LINKED, E_PF_EMAIL_ADDRESS_NOT_AVAILABLE, E_PF_INVALID_EMAIL_ADDRESS, E_PF_INVALID_PASSWORD, E_PF_INVALID_USERNAME, E_PF_USERNAME_NOT_AVAILABLE or any of the global PlayFab Service errors. See doc page "Handling PlayFab Errors" for more details on error handling.
  
  
## Requirements  
  
**Header:** PFAccountManagement.h
  
## See also  
[PFAccountManagement members](../pfaccountmanagement_members.md)  

  
  
