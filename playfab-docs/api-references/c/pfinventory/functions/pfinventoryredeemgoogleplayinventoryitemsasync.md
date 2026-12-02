---
author: jasonsandlin
title: "PFInventoryRedeemGooglePlayInventoryItemsAsync"
description: "Redeem items."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 09/08/2026
---

# PFInventoryRedeemGooglePlayInventoryItemsAsync  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfinventory/functions/pfinventoryredeemgoogleplayinventoryitemsasync)

Redeem items.  

## Syntax  
  
```cpp
HRESULT PFInventoryRedeemGooglePlayInventoryItemsAsync(  
    PFEntityHandle entityHandle,  
    const PFInventoryRedeemGooglePlayInventoryItemsRequest* request,  
    XAsyncBlock* async  
)  
```  
  
### Parameters  
  
**`entityHandle`** &nbsp; PFEntityHandle  
  
PFEntityHandle to use for authentication.  
  
**`request`** &nbsp; [PFInventoryRedeemGooglePlayInventoryItemsRequest*](../../pfinventorytypes/structs/pfinventoryredeemgoogleplayinventoryitemsrequest.md)  
  
Populated request object.  
  
**`async`** &nbsp; XAsyncBlock*  
*_Inout_*  
  
XAsyncBlock for the async operation.  
  
  
### Return value
Type: HRESULT
  
Result code for this API operation.
  
## Remarks  
  
This API is available on Windows and Android. Redeem items from the Google Play Store. When the asynchronous task is complete, call [PFInventoryRedeemGooglePlayInventoryItemsGetResultSize](pfinventoryredeemgoogleplayinventoryitemsgetresultsize.md) and [PFInventoryRedeemGooglePlayInventoryItemsGetResult](pfinventoryredeemgoogleplayinventoryitemsgetresult.md) to get the result.
  
## Requirements  
  
**Header:** PFInventory.h
  
## See also  
[PFInventory members](../pfinventory_members.md)  

  
  
