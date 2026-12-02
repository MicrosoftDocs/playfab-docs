---
author: jasonsandlin
title: "PFTitleDataManagementServerGetTitleNewsAsync"
description: "Retrieves the title news feed, as configured in the developer portal"
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFTitleDataManagementServerGetTitleNewsAsync  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pftitledatamanagement/functions/pftitledatamanagementservergettitlenewsasync)

Retrieves the title news feed, as configured in the developer portal  

## Syntax  
  
```cpp
HRESULT PFTitleDataManagementServerGetTitleNewsAsync(  
    PFEntityHandle titleEntityHandle,  
    const PFTitleDataManagementGetTitleNewsRequest* request,  
    XAsyncBlock* async  
)  
```  
  
### Parameters  
  
**`titleEntityHandle`** &nbsp; PFEntityHandle  
  
PFEntityHandle for a title Entity obtained using PFAuthenticationGetEntityWithSecretKeyAsync.  
  
**`request`** &nbsp; [PFTitleDataManagementGetTitleNewsRequest*](../../pftitledatamanagementtypes/structs/pftitledatamanagementgettitlenewsrequest.md)  
  
Populated request object.  
  
**`async`** &nbsp; XAsyncBlock*  
*_Inout_*  
  
XAsyncBlock for the async operation.  
  
  
### Return value
Type: HRESULT
  
Result code for this API operation.
  
## Remarks  
  
This API is available on Win32, Linux, and macOS. When the asynchronous task is complete, call [PFTitleDataManagementServerGetTitleNewsGetResultSize](pftitledatamanagementservergettitlenewsgetresultsize.md) and [PFTitleDataManagementServerGetTitleNewsGetResult](pftitledatamanagementservergettitlenewsgetresult.md) to get the result.
  
## Requirements  
  
**Header:** PFTitleDataManagement.h
  
## See also  
[PFTitleDataManagement members](../pftitledatamanagement_members.md)  

  
  
