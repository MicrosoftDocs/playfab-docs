---
author: jasonsandlin
title: "PFInventoryInventoryOperation"
description: "PFInventoryInventoryOperation data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFInventoryInventoryOperation  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfinventorytypes/structs/pfinventoryinventoryoperation)

PFInventoryInventoryOperation data model.  

## Syntax  
  
```cpp
typedef struct PFInventoryInventoryOperation {  
    PFInventoryAddInventoryItemsOperation const* add;  
    PFInventoryDeleteInventoryItemsOperation const* deleteOp;  
    PFInventoryPurchaseInventoryItemsOperation const* purchase;  
    PFInventorySubtractInventoryItemsOperation const* subtract;  
    PFInventoryTransferInventoryItemsOperation const* transfer;  
    PFInventoryUpdateInventoryItemsOperation const* update;  
} PFInventoryInventoryOperation;  
```
  
### Members  
  
**`add`** &nbsp; [PFInventoryAddInventoryItemsOperation](pfinventoryaddinventoryitemsoperation.md) const*  
*may be nullptr*  
  
(Optional) The add operation.
  
**`deleteOp`** &nbsp; [PFInventoryDeleteInventoryItemsOperation](pfinventorydeleteinventoryitemsoperation.md) const*  
*may be nullptr*  
  
(Optional) The delete operation.
  
**`purchase`** &nbsp; [PFInventoryPurchaseInventoryItemsOperation](pfinventorypurchaseinventoryitemsoperation.md) const*  
*may be nullptr*  
  
(Optional) The purchase operation.
  
**`subtract`** &nbsp; [PFInventorySubtractInventoryItemsOperation](pfinventorysubtractinventoryitemsoperation.md) const*  
*may be nullptr*  
  
(Optional) The subtract operation.
  
**`transfer`** &nbsp; [PFInventoryTransferInventoryItemsOperation](pfinventorytransferinventoryitemsoperation.md) const*  
*may be nullptr*  
  
(Optional) The transfer operation.
  
**`update`** &nbsp; [PFInventoryUpdateInventoryItemsOperation](pfinventoryupdateinventoryitemsoperation.md) const*  
*may be nullptr*  
  
(Optional) The update operation.
  
  
## Requirements  
  
**Header:** PFInventoryTypes.h
  
## See also  
[PFInventoryTypes members](../pfinventorytypes_members.md)  

  
  
