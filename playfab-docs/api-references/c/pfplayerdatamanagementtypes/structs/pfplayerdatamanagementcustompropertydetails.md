---
author: jasonsandlin
title: "PFPlayerDataManagementCustomPropertyDetails"
description: "PFPlayerDataManagementCustomPropertyDetails data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 09/08/2026
---

# PFPlayerDataManagementCustomPropertyDetails  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfplayerdatamanagementtypes/structs/pfplayerdatamanagementcustompropertydetails)

PFPlayerDataManagementCustomPropertyDetails data model.  

## Syntax  
  
```cpp
typedef struct PFPlayerDataManagementCustomPropertyDetails {  
    const char* name;  
    PFJsonObject value;  
} PFPlayerDataManagementCustomPropertyDetails;  
```
  
### Members  
  
**`name`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The custom property's name.
  
**`value`** &nbsp; [PFJsonObject](../../pftypes/structs/pfjsonobject.md)  
  
(Optional) The custom property's value.
  
  
## Requirements  
  
**Header:** PFPlayerDataManagementTypes.h
  
## See also  
[PFPlayerDataManagementTypes members](../pfplayerdatamanagementtypes_members.md)  

  
  
