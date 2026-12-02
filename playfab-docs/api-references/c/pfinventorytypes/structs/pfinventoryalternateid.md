---
author: jasonsandlin
title: "PFInventoryAlternateId"
description: "PFInventoryAlternateId data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFInventoryAlternateId  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfinventorytypes/structs/pfinventoryalternateid)

PFInventoryAlternateId data model.  

## Syntax  
  
```cpp
typedef struct PFInventoryAlternateId {  
    const char* type;  
    const char* value;  
} PFInventoryAlternateId;  
```
  
### Members  
  
**`type`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) Type of the alternate ID.
  
**`value`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) Value of the alternate ID.
  
  
## Requirements  
  
**Header:** PFInventoryTypes.h
  
## See also  
[PFInventoryTypes members](../pfinventorytypes_members.md)  

  
  
