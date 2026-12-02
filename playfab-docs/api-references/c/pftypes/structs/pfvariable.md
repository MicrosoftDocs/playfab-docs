---
author: jasonsandlin
title: "PFVariable"
description: "PFVariable data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFVariable  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pftypes/structs/pfvariable)

PFVariable data model.  

## Syntax  
  
```cpp
typedef struct PFVariable {  
    const char* name;  
    const char* value;  
} PFVariable;  
```
  
### Members  
  
**`name`** &nbsp; const char*  
*is null-terminated*  
  
Name of the variable.
  
**`value`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) Value of the variable.
  
  
## Requirements  
  
**Header:** PFTypes.h
  
## See also  
[PFTypes members](../pftypes_members.md)  

  
  
