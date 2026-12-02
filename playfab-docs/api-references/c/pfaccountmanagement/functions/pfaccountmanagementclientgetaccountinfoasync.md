---
author: jasonsandlin
title: "PFAccountManagementClientGetAccountInfoAsync"
description: "Retrieves the user's PlayFab account details"
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFAccountManagementClientGetAccountInfoAsync  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfaccountmanagement/functions/pfaccountmanagementclientgetaccountinfoasync)

Retrieves the user's PlayFab account details  

## Syntax  
  
```cpp
HRESULT PFAccountManagementClientGetAccountInfoAsync(  
    PFEntityHandle entityHandle,  
    const PFAccountManagementGetAccountInfoRequest* request,  
    XAsyncBlock* async  
)  
```  
  
### Parameters  
  
**`entityHandle`** &nbsp; PFEntityHandle  
  
PFEntityHandle to use for authentication.  
  
**`request`** &nbsp; [PFAccountManagementGetAccountInfoRequest*](../../pfaccountmanagementtypes/structs/pfaccountmanagementgetaccountinforequest.md)  
  
Populated request object.  
  
**`async`** &nbsp; XAsyncBlock*  
*_Inout_*  
  
XAsyncBlock for the async operation.  
  
  
### Return value
Type: HRESULT
  
Result code for this API operation.
  
## Remarks  
  
This API is available on all platforms. When the asynchronous task is complete, call [PFAccountManagementClientGetAccountInfoGetResultSize](pfaccountmanagementclientgetaccountinfogetresultsize.md) and [PFAccountManagementClientGetAccountInfoGetResult](pfaccountmanagementclientgetaccountinfogetresult.md) to get the result.
  
## Requirements  
  
**Header:** PFAccountManagement.h
  
## See also  
[PFAccountManagement members](../pfaccountmanagement_members.md)  

  
  
