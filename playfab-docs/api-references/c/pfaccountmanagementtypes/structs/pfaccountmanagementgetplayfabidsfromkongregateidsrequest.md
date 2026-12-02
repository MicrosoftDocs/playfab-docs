---
author: jasonsandlin
title: "PFAccountManagementGetPlayFabIDsFromKongregateIDsRequest"
description: "PFAccountManagementGetPlayFabIDsFromKongregateIDsRequest data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 09/08/2026
---

# PFAccountManagementGetPlayFabIDsFromKongregateIDsRequest  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfaccountmanagementtypes/structs/pfaccountmanagementgetplayfabidsfromkongregateidsrequest)

PFAccountManagementGetPlayFabIDsFromKongregateIDsRequest data model.  

## Syntax  
  
```cpp
typedef struct PFAccountManagementGetPlayFabIDsFromKongregateIDsRequest {  
    const char* const* kongregateIDs;  
    uint32_t kongregateIDsCount;  
} PFAccountManagementGetPlayFabIDsFromKongregateIDsRequest;  
```
  
### Members  
  
**`kongregateIDs`** &nbsp; const char* const*  
  
Array of unique Kongregate identifiers (Kongregate's user_id) for which the title needs to get PlayFab identifiers. The array cannot exceed 25 in length.
  
**`kongregateIDsCount`** &nbsp; uint32_t  
  
Count of kongregateIDs
  
  
## Requirements  
  
**Header:** PFAccountManagementTypes.h
  
## See also  
[PFAccountManagementTypes members](../pfaccountmanagementtypes_members.md)  

  
  
