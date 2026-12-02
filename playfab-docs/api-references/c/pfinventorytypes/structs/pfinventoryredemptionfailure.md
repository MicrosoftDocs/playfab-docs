---
author: jasonsandlin
title: "PFInventoryRedemptionFailure"
description: "PFInventoryRedemptionFailure data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFInventoryRedemptionFailure  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfinventorytypes/structs/pfinventoryredemptionfailure)

PFInventoryRedemptionFailure data model.  

## Syntax  
  
```cpp
typedef struct PFInventoryRedemptionFailure {  
    const char* failureCode;  
    const char* failureDetails;  
    const char* marketplaceAlternateId;  
    const char* marketplaceTransactionId;  
} PFInventoryRedemptionFailure;  
```
  
### Members  
  
**`failureCode`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The marketplace failure code.
  
**`failureDetails`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The marketplace error details explaining why the offer failed to redeem.
  
**`marketplaceAlternateId`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The Marketplace Alternate ID being redeemed.
  
**`marketplaceTransactionId`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The transaction id in the external marketplace.
  
  
## Requirements  
  
**Header:** PFInventoryTypes.h
  
## See also  
[PFInventoryTypes members](../pfinventorytypes_members.md)  

  
  
