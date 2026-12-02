---
author: jasonsandlin
title: "PFMultiplayerServerBuildSelectionCriterion"
description: "PFMultiplayerServerBuildSelectionCriterion data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFMultiplayerServerBuildSelectionCriterion  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfmultiplayerservertypes/structs/pfmultiplayerserverbuildselectioncriterion)

PFMultiplayerServerBuildSelectionCriterion data model.  

## Syntax  
  
```cpp
typedef struct PFMultiplayerServerBuildSelectionCriterion {  
    PFUint32DictionaryEntry const* buildWeightDistribution;  
    uint32_t buildWeightDistributionCount;  
} PFMultiplayerServerBuildSelectionCriterion;  
```
  
### Members  
  
**`buildWeightDistribution`** &nbsp; [PFUint32DictionaryEntry](../../pftypes/structs/pfuint32dictionaryentry.md) const*  
*may be nullptr*  
  
(Optional) Dictionary of build ids and their respective weights for distribution of allocation requests.
  
**`buildWeightDistributionCount`** &nbsp; uint32_t  
  
Count of buildWeightDistribution
  
  
## Requirements  
  
**Header:** PFMultiplayerServerTypes.h
  
## See also  
[PFMultiplayerServerTypes members](../pfmultiplayerservertypes_members.md)  

  
  
