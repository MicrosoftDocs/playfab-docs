---
author: jasonsandlin
title: "PFPlayerDataManagementDeletedPropertyDetails"
description: "PFPlayerDataManagementDeletedPropertyDetails data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 09/08/2026
---

# PFPlayerDataManagementDeletedPropertyDetails  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfplayerdatamanagementtypes/structs/pfplayerdatamanagementdeletedpropertydetails)

PFPlayerDataManagementDeletedPropertyDetails data model.  

## Syntax  
  
```cpp
typedef struct PFPlayerDataManagementDeletedPropertyDetails {  
    const char* name;  
    bool wasDeleted;  
} PFPlayerDataManagementDeletedPropertyDetails;  
```
  
### Members  
  
**`name`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The name of the property which was requested to be deleted.
  
**`wasDeleted`** &nbsp; bool  
  
Indicates whether or not the property was deleted. If false, no property with that name existed.
  
  
## Requirements  
  
**Header:** PFPlayerDataManagementTypes.h
  
## See also  
[PFPlayerDataManagementTypes members](../pfplayerdatamanagementtypes_members.md)  

  
  
