---
author: jasonsandlin
title: "PFInventoryAddInventoryItemsAsync"
description: "Add inventory items. Up to 10,000 stacks of items can be added to a single inventory collection. Stack size is uncapped."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFInventoryAddInventoryItemsAsync  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfinventory/functions/pfinventoryaddinventoryitemsasync)

Add inventory items. Up to 10,000 stacks of items can be added to a single inventory collection. Stack size is uncapped.  

## Syntax  
  
```cpp
HRESULT PFInventoryAddInventoryItemsAsync(  
    PFEntityHandle entityHandle,  
    const PFInventoryAddInventoryItemsRequest* request,  
    XAsyncBlock* async  
)  
```  
  
### Parameters  
  
**`entityHandle`** &nbsp; PFEntityHandle  
  
PFEntityHandle to use for authentication.  
  
**`request`** &nbsp; [PFInventoryAddInventoryItemsRequest*](../../pfinventorytypes/structs/pfinventoryaddinventoryitemsrequest.md)  
  
Populated request object.  
  
**`async`** &nbsp; XAsyncBlock*  
*_Inout_*  
  
XAsyncBlock for the async operation.  
  
  
### Return value
Type: HRESULT
  
Result code for this API operation.
  
## Remarks  
  
This API is available on all platforms. Given an entity type, entity identifier and container details, will add the specified inventory items. When the asynchronous task is complete, call [PFInventoryAddInventoryItemsGetResultSize](pfinventoryaddinventoryitemsgetresultsize.md) and [PFInventoryAddInventoryItemsGetResult](pfinventoryaddinventoryitemsgetresult.md) to get the result.
  
## Requirements  
  
**Header:** PFInventory.h
  
## See also  
[PFInventory members](../pfinventory_members.md)  

  
  
