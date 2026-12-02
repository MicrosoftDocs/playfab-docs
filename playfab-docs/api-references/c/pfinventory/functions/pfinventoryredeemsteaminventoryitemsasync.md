---
author: jasonsandlin
title: "PFInventoryRedeemSteamInventoryItemsAsync"
description: "Redeem items."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFInventoryRedeemSteamInventoryItemsAsync  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfinventory/functions/pfinventoryredeemsteaminventoryitemsasync)

Redeem items.  

## Syntax  
  
```cpp
HRESULT PFInventoryRedeemSteamInventoryItemsAsync(  
    PFEntityHandle entityHandle,  
    const PFInventoryRedeemSteamInventoryItemsRequest* request,  
    XAsyncBlock* async  
)  
```  
  
### Parameters  
  
**`entityHandle`** &nbsp; PFEntityHandle  
  
PFEntityHandle to use for authentication.  
  
**`request`** &nbsp; [PFInventoryRedeemSteamInventoryItemsRequest*](../../pfinventorytypes/structs/pfinventoryredeemsteaminventoryitemsrequest.md)  
  
Populated request object.  
  
**`async`** &nbsp; XAsyncBlock*  
*_Inout_*  
  
XAsyncBlock for the async operation.  
  
  
### Return value
Type: HRESULT
  
Result code for this API operation.
  
## Remarks  
  
This API is available on Win32, Linux, and macOS. Redeem inventory items from Steam. When the asynchronous task is complete, call [PFInventoryRedeemSteamInventoryItemsGetResultSize](pfinventoryredeemsteaminventoryitemsgetresultsize.md) and [PFInventoryRedeemSteamInventoryItemsGetResult](pfinventoryredeemsteaminventoryitemsgetresult.md) to get the result.
  
## Requirements  
  
**Header:** PFInventory.h
  
## See also  
[PFInventory members](../pfinventory_members.md)  

  
  
