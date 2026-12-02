---
author: jasonsandlin
title: "PFInventoryRedemptionSuccess"
description: "PFInventoryRedemptionSuccess data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 09/08/2026
---

# PFInventoryRedemptionSuccess  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfinventorytypes/structs/pfinventoryredemptionsuccess)

PFInventoryRedemptionSuccess data model.  

## Syntax  
  
```cpp
typedef struct PFInventoryRedemptionSuccess {  
    time_t const* expirationTimestamp;  
    const char* marketplaceAlternateId;  
    const char* marketplaceTransactionId;  
    time_t successTimestamp;  
} PFInventoryRedemptionSuccess;  
```
  
### Members  
  
**`expirationTimestamp`** &nbsp; time_t const*  
*may be nullptr*  
  
(Optional) The timestamp for when the redeem expired.
  
**`marketplaceAlternateId`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The Marketplace Alternate ID being redeemed.
  
**`marketplaceTransactionId`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The transaction id in the external marketplace.
  
**`successTimestamp`** &nbsp; time_t  
  
The timestamp for when the redeem was completed.
  
  
## Requirements  
  
**Header:** PFInventoryTypes.h
  
## See also  
[PFInventoryTypes members](../pfinventorytypes_members.md)  

  
  
