---
author: jasonsandlin
title: "PFInventoryTransaction"
description: "PFInventoryTransaction data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 09/08/2026
---

# PFInventoryTransaction  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfinventorytypes/structs/pfinventorytransaction)

PFInventoryTransaction data model.  

## Syntax  
  
```cpp
typedef struct PFInventoryTransaction {  
    const char* apiName;  
    PFInventoryTransactionClawbackDetails const* clawbackDetails;  
    PFStringDictionaryEntry const* customTags;  
    uint32_t customTagsCount;  
    const char* itemType;  
    PFInventoryTransactionOperation const* operations;  
    uint32_t operationsCount;  
    const char* operationType;  
    PFInventoryTransactionPurchaseDetails const* purchaseDetails;  
    PFInventoryTransactionRedeemDetails const* redeemDetails;  
    time_t timestamp;  
    const char* transactionId;  
    PFInventoryTransactionTransferDetails const* transferDetails;  
} PFInventoryTransaction;  
```
  
### Members  
  
**`apiName`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The API call that caused this transaction.
  
**`clawbackDetails`** &nbsp; [PFInventoryTransactionClawbackDetails](pfinventorytransactionclawbackdetails.md) const*  
*may be nullptr*  
  
(Optional) Additional details about the transaction. Null if it was not a clawback operation.
  
**`customTags`** &nbsp; [PFStringDictionaryEntry](../../pftypes/structs/pfstringdictionaryentry.md) const*  
*may be nullptr*  
  
(Optional) The custom tags associated with this transactions.
  
**`customTagsCount`** &nbsp; uint32_t  
  
Count of customTags
  
**`itemType`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The type of item that the the operation occurred on.
  
**`operations`** &nbsp; [PFInventoryTransactionOperation](pfinventorytransactionoperation.md) const*  
*may be nullptr*  
  
(Optional) The operations that occurred.
  
**`operationsCount`** &nbsp; uint32_t  
  
Count of operations
  
**`operationType`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The type of operation that was run.
  
**`purchaseDetails`** &nbsp; [PFInventoryTransactionPurchaseDetails](pfinventorytransactionpurchasedetails.md) const*  
*may be nullptr*  
  
(Optional) Additional details about the transaction. Null if it was not a purchase operation.
  
**`redeemDetails`** &nbsp; [PFInventoryTransactionRedeemDetails](pfinventorytransactionredeemdetails.md) const*  
*may be nullptr*  
  
(Optional) Additional details about the transaction. Null if it was not a redeem operation.
  
**`timestamp`** &nbsp; time_t  
  
The time this transaction occurred in UTC.
  
**`transactionId`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The id of the transaction. This should be treated like an opaque token.
  
**`transferDetails`** &nbsp; [PFInventoryTransactionTransferDetails](pfinventorytransactiontransferdetails.md) const*  
*may be nullptr*  
  
(Optional) Additional details about the transaction. Null if it was not a transfer operation.
  
  
## Requirements  
  
**Header:** PFInventoryTypes.h
  
## See also  
[PFInventoryTypes members](../pfinventorytypes_members.md)  

  
  
