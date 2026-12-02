---
author: jasonsandlin
title: "PFInventoryRedeemGooglePlayInventoryItemsRequest"
description: "PFInventoryRedeemGooglePlayInventoryItemsRequest data model. Redeem items from the Google Play Store."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/13/2026
---

# PFInventoryRedeemGooglePlayInventoryItemsRequest  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfinventorytypes/structs/pfinventoryredeemgoogleplayinventoryitemsrequest)

PFInventoryRedeemGooglePlayInventoryItemsRequest data model. Redeem items from the Google Play Store.  

## Syntax  
  
```cpp
typedef struct PFInventoryRedeemGooglePlayInventoryItemsRequest {  
    const char* collectionId;  
    PFStringDictionaryEntry const* customTags;  
    uint32_t customTagsCount;  
    PFEntityKey const* entity;  
    PFInventoryGooglePlayProductPurchase const* const* purchases;  
    uint32_t purchasesCount;  
} PFInventoryRedeemGooglePlayInventoryItemsRequest;  
```
  
### Members  
  
**`collectionId`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The id of the entity's collection to perform this action on. (Default="default").
  
**`customTags`** &nbsp; [PFStringDictionaryEntry](../../pftypes/structs/pfstringdictionaryentry.md) const*  
*may be nullptr*  
  
(Optional) The optional custom tags associated with the request (for example, build number, external trace identifiers, etc.).
  
**`customTagsCount`** &nbsp; uint32_t  
  
Count of customTags
  
**`entity`** &nbsp; [PFEntityKey](../../pftypes/structs/pfentitykey-c.md) const*  
*may be nullptr*  
  
(Optional) The entity to perform this action on.
  
**`purchases`** &nbsp; [PFInventoryGooglePlayProductPurchase](pfinventorygoogleplayproductpurchase.md) const* const*  
*may be nullptr*  
  
(Optional) The list of purchases to redeem. An array of `purchasesCount` pointers.
  
**`purchasesCount`** &nbsp; uint32_t  
  
Count of purchases
  
  
## Requirements  
  
**Header:** PFInventoryTypes.h
  
## See also  
[PFInventoryTypes members](../pfinventorytypes_members.md)  

  
  
