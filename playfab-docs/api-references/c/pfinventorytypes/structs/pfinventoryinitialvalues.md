---
author: jasonsandlin
title: "PFInventoryInitialValues"
description: "PFInventoryInitialValues data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFInventoryInitialValues  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfinventorytypes/structs/pfinventoryinitialvalues)

PFInventoryInitialValues data model.  

## Syntax  
  
```cpp
typedef struct PFInventoryInitialValues {  
    PFJsonObject displayProperties;  
} PFInventoryInitialValues;  
```
  
### Members  
  
**`displayProperties`** &nbsp; [PFJsonObject](../../pftypes/structs/pfjsonobject.md)  
  
(Optional) Game specific properties for display purposes. The Display Properties field has a 1000 byte limit.
  
  
## Requirements  
  
**Header:** PFInventoryTypes.h
  
## See also  
[PFInventoryTypes members](../pfinventorytypes_members.md)  

  
  
