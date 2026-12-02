---
author: jasonsandlin
title: "PFAccountManagementSetDisplayNameAsync"
description: "Update the display name of the entity"
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 09/08/2026
---

# PFAccountManagementSetDisplayNameAsync  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfaccountmanagement/functions/pfaccountmanagementsetdisplaynameasync)

Update the display name of the entity  

## Syntax  
  
```cpp
HRESULT PFAccountManagementSetDisplayNameAsync(  
    PFEntityHandle entityHandle,  
    const PFAccountManagementSetDisplayNameRequest* request,  
    XAsyncBlock* async  
)  
```  
  
### Parameters  
  
**`entityHandle`** &nbsp; PFEntityHandle  
  
PFEntityHandle to use for authentication.  
  
**`request`** &nbsp; [PFAccountManagementSetDisplayNameRequest*](../../pfaccountmanagementtypes/structs/pfaccountmanagementsetdisplaynamerequest.md)  
  
Populated request object.  
  
**`async`** &nbsp; XAsyncBlock*  
*_Inout_*  
  
XAsyncBlock for the async operation.  
  
  
### Return value
Type: HRESULT
  
Result code for this API operation.
  
## Remarks  
  
This API is available on all platforms. Given an entity profile, will update its display name to the one passed in if the profile's version is equal to the specified value See also ProfileGetProfileAsync. When the asynchronous task is complete, call [PFAccountManagementSetDisplayNameGetResultSize](pfaccountmanagementsetdisplaynamegetresultsize.md) and [PFAccountManagementSetDisplayNameGetResult](pfaccountmanagementsetdisplaynamegetresult.md) to get the result.
  
## Requirements  
  
**Header:** PFAccountManagement.h
  
## See also  
[PFAccountManagement members](../pfaccountmanagement_members.md)  

  
  
