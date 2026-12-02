---
author: jasonsandlin
title: "PFTitleDataManagementClientGetTitleNewsAsync"
description: "Retrieves the title news feed, as configured in the developer portal"
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFTitleDataManagementClientGetTitleNewsAsync  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pftitledatamanagement/functions/pftitledatamanagementclientgettitlenewsasync)

Retrieves the title news feed, as configured in the developer portal  

## Syntax  
  
```cpp
HRESULT PFTitleDataManagementClientGetTitleNewsAsync(  
    PFEntityHandle entityHandle,  
    const PFTitleDataManagementGetTitleNewsRequest* request,  
    XAsyncBlock* async  
)  
```  
  
### Parameters  
  
**`entityHandle`** &nbsp; PFEntityHandle  
  
PFEntityHandle to use for authentication.  
  
**`request`** &nbsp; [PFTitleDataManagementGetTitleNewsRequest*](../../pftitledatamanagementtypes/structs/pftitledatamanagementgettitlenewsrequest.md)  
  
Populated request object.  
  
**`async`** &nbsp; XAsyncBlock*  
*_Inout_*  
  
XAsyncBlock for the async operation.  
  
  
### Return value
Type: HRESULT
  
Result code for this API operation.
  
## Remarks  
  
This API is available on all platforms. When the asynchronous task is complete, call [PFTitleDataManagementClientGetTitleNewsGetResultSize](pftitledatamanagementclientgettitlenewsgetresultsize.md) and [PFTitleDataManagementClientGetTitleNewsGetResult](pftitledatamanagementclientgettitlenewsgetresult.md) to get the result.
  
## Requirements  
  
**Header:** PFTitleDataManagement.h
  
## See also  
[PFTitleDataManagement members](../pftitledatamanagement_members.md)  

  
  
