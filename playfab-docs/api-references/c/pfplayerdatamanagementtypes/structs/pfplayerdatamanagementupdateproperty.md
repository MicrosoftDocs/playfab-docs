---
author: jasonsandlin
title: "PFPlayerDataManagementUpdateProperty"
description: "PFPlayerDataManagementUpdateProperty data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 09/08/2026
---

# PFPlayerDataManagementUpdateProperty  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfplayerdatamanagementtypes/structs/pfplayerdatamanagementupdateproperty)

PFPlayerDataManagementUpdateProperty data model.  

## Syntax  
  
```cpp
typedef struct PFPlayerDataManagementUpdateProperty {  
    const char* name;  
    PFJsonObject value;  
} PFPlayerDataManagementUpdateProperty;  
```
  
### Members  
  
**`name`** &nbsp; const char*  
*is null-terminated*  
  
Name of the custom property. Can contain Unicode letters and digits. They are limited in size.
  
**`value`** &nbsp; [PFJsonObject](../../pftypes/structs/pfjsonobject.md)  
  
Value of the custom property. Limited to booleans, numbers, and strings.
  
  
## Requirements  
  
**Header:** PFPlayerDataManagementTypes.h
  
## See also  
[PFPlayerDataManagementTypes members](../pfplayerdatamanagementtypes_members.md)  

  
  
