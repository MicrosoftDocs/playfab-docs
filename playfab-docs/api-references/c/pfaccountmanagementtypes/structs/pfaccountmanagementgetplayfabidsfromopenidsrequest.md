---
author: jasonsandlin
title: "PFAccountManagementGetPlayFabIDsFromOpenIdsRequest"
description: "PFAccountManagementGetPlayFabIDsFromOpenIdsRequest data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 09/08/2026
---

# PFAccountManagementGetPlayFabIDsFromOpenIdsRequest  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfaccountmanagementtypes/structs/pfaccountmanagementgetplayfabidsfromopenidsrequest)

PFAccountManagementGetPlayFabIDsFromOpenIdsRequest data model.  

## Syntax  
  
```cpp
typedef struct PFAccountManagementGetPlayFabIDsFromOpenIdsRequest {  
    PFAccountManagementOpenIdSubjectIdentifier const* openIdSubjectIdentifiers;  
    uint32_t openIdSubjectIdentifiersCount;  
} PFAccountManagementGetPlayFabIDsFromOpenIdsRequest;  
```
  
### Members  
  
**`openIdSubjectIdentifiers`** &nbsp; [PFAccountManagementOpenIdSubjectIdentifier](pfaccountmanagementopenidsubjectidentifier.md) const*  
  
Array of unique OpenId Connect identifiers for which the title needs to get PlayFab identifiers. The array cannot exceed 10 in length.
  
**`openIdSubjectIdentifiersCount`** &nbsp; uint32_t  
  
Count of openIdSubjectIdentifiers
  
  
## Requirements  
  
**Header:** PFAccountManagementTypes.h
  
## See also  
[PFAccountManagementTypes members](../pfaccountmanagementtypes_members.md)  

  
  
