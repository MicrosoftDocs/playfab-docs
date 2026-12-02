---
author: jasonsandlin
title: "PFTreatmentAssignment"
description: "PFTreatmentAssignment data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: "11/13/2026"
---

# PFTreatmentAssignment  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pftypes/structs/pftreatmentassignment)

PFTreatmentAssignment data model.  

## Syntax  
  
```cpp
typedef struct PFTreatmentAssignment {  
    PFVariable const* const* variables;  
    uint32_t variablesCount;  
    const char* const* variants;  
    uint32_t variantsCount;  
} PFTreatmentAssignment;  
```
  
### Members  
  
**`variables`** &nbsp; [PFVariable](pfvariable.md) const* const*  
*may be nullptr*  
  
(Optional) List of the experiment variables. An array of `variablesCount` pointers.
  
**`variablesCount`** &nbsp; uint32_t  
  
Count of variables
  
**`variants`** &nbsp; const char* const*  
*may be nullptr*  
  
(Optional) List of the experiment variants.
  
**`variantsCount`** &nbsp; uint32_t  
  
Count of variants
  
  
## Requirements  
  
**Header:** PFTypes.h
  
## See also  
[PFTypes members](../pftypes_members.md)  

  
  
