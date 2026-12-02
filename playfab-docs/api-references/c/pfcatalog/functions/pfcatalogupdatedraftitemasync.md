---
author: jasonsandlin
title: "PFCatalogUpdateDraftItemAsync"
description: "Update the metadata for an item in the working catalog. Note: SAS tokens provided are valid for 1 hour."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 09/08/2026
---

# PFCatalogUpdateDraftItemAsync  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfcatalog/functions/pfcatalogupdatedraftitemasync)

Update the metadata for an item in the working catalog. Note: SAS tokens provided are valid for 1 hour.  

## Syntax  
  
```cpp
HRESULT PFCatalogUpdateDraftItemAsync(  
    PFEntityHandle entityHandle,  
    const PFCatalogUpdateDraftItemRequest* request,  
    XAsyncBlock* async  
)  
```  
  
### Parameters  
  
**`entityHandle`** &nbsp; PFEntityHandle  
  
PFEntityHandle to use for authentication.  
  
**`request`** &nbsp; [PFCatalogUpdateDraftItemRequest*](../../pfcatalogtypes/structs/pfcatalogupdatedraftitemrequest.md)  
  
Populated request object.  
  
**`async`** &nbsp; XAsyncBlock*  
*_Inout_*  
  
XAsyncBlock for the async operation.  
  
  
### Return value
Type: HRESULT
  
Result code for this API operation.
  
## Remarks  
  
This API is available on all platforms. When the asynchronous task is complete, call [PFCatalogUpdateDraftItemGetResultSize](pfcatalogupdatedraftitemgetresultsize.md) and [PFCatalogUpdateDraftItemGetResult](pfcatalogupdatedraftitemgetresult.md) to get the result.
  
## Requirements  
  
**Header:** PFCatalog.h
  
## See also  
[PFCatalog members](../pfcatalog_members.md)  

  
  
