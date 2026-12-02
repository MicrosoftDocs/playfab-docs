---
author: jasonsandlin
title: "PFEntityKey C API"
description: "PFEntityKey data model. Combined entity type and ID structure which uniquely identifies a single entity."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 09/08/2026
---

# PFEntityKey C API 

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pftypes/structs/pfentitykey-c)

PFEntityKey data model. Combined entity type and ID structure which uniquely identifies a single entity.  

## Syntax  
  
```cpp
typedef struct PFEntityKey {  
    const char* id;  
    const char* type;  
} PFEntityKey;  
```
  
### Members  
  
**`id`** &nbsp; const char*  
*is null-terminated*  
  
Unique ID of the entity.
  
**`type`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) Entity type. See https://docs.microsoft.com/gaming/playfab/features/data/entities/available-built-in-entity-types.
  
  
## Requirements  
  
**Header:** PFTypes.h
  
## See also  
[PFTypes members](../pftypes_members.md)  

  
  
