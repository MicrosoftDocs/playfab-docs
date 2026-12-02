---
author: jasonsandlin
title: "PFCatalogCreateDraftItemAsync"
description: "Creates a new item in the working catalog using provided metadata. Note: SAS tokens provided are valid for 1 hour."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 09/08/2026
---

# PFCatalogCreateDraftItemAsync  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfcatalog/functions/pfcatalogcreatedraftitemasync)

Creates a new item in the working catalog using provided metadata. Note: SAS tokens provided are valid for 1 hour.  

## Syntax  
  
```cpp
HRESULT PFCatalogCreateDraftItemAsync(  
    PFEntityHandle entityHandle,  
    const PFCatalogCreateDraftItemRequest* request,  
    XAsyncBlock* async  
)  
```  
  
### Parameters  
  
**`entityHandle`** &nbsp; PFEntityHandle  
  
PFEntityHandle to use for authentication.  
  
**`request`** &nbsp; [PFCatalogCreateDraftItemRequest*](../../pfcatalogtypes/structs/pfcatalogcreatedraftitemrequest.md)  
  
Populated request object.  
  
**`async`** &nbsp; XAsyncBlock*  
*_Inout_*  
  
XAsyncBlock for the async operation.  
  
  
### Return value
Type: HRESULT
  
Result code for this API operation.
  
## Remarks  
  
This API is available on all platforms. The item will not be published to the public catalog until the PublishItem API is called for the item. When the asynchronous task is complete, call [PFCatalogCreateDraftItemGetResultSize](pfcatalogcreatedraftitemgetresultsize.md) and [PFCatalogCreateDraftItemGetResult](pfcatalogcreatedraftitemgetresult.md) to get the result.
  
## Requirements  
  
**Header:** PFCatalog.h
  
## See also  
[PFCatalog members](../pfcatalog_members.md)  

  
  
