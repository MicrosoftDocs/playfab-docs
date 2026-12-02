---
author: jasonsandlin
title: "PFInventoryUpdateInventoryItemsAsync"
description: "Update inventory items"
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFInventoryUpdateInventoryItemsAsync  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfinventory/functions/pfinventoryupdateinventoryitemsasync)

Update inventory items  

## Syntax  
  
```cpp
HRESULT PFInventoryUpdateInventoryItemsAsync(  
    PFEntityHandle entityHandle,  
    const PFInventoryUpdateInventoryItemsRequest* request,  
    XAsyncBlock* async  
)  
```  
  
### Parameters  
  
**`entityHandle`** &nbsp; PFEntityHandle  
  
PFEntityHandle to use for authentication.  
  
**`request`** &nbsp; [PFInventoryUpdateInventoryItemsRequest*](../../pfinventorytypes/structs/pfinventoryupdateinventoryitemsrequest.md)  
  
Populated request object.  
  
**`async`** &nbsp; XAsyncBlock*  
*_Inout_*  
  
XAsyncBlock for the async operation.  
  
  
### Return value
Type: HRESULT
  
Result code for this API operation.
  
## Remarks  
  
This API is available on all platforms. Given an entity type, entity identifier and container details, will update the entity's inventory items. When the asynchronous task is complete, call [PFInventoryUpdateInventoryItemsGetResultSize](pfinventoryupdateinventoryitemsgetresultsize.md) and [PFInventoryUpdateInventoryItemsGetResult](pfinventoryupdateinventoryitemsgetresult.md) to get the result.
  
## Requirements  
  
**Header:** PFInventory.h
  
## See also  
[PFInventory members](../pfinventory_members.md)  

  
  
