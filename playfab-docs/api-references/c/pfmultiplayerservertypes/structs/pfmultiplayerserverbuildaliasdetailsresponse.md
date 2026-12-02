---
author: jasonsandlin
title: "PFMultiplayerServerBuildAliasDetailsResponse"
description: "PFMultiplayerServerBuildAliasDetailsResponse data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: "11/13/2026"
---

# PFMultiplayerServerBuildAliasDetailsResponse  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfmultiplayerservertypes/structs/pfmultiplayerserverbuildaliasdetailsresponse)

PFMultiplayerServerBuildAliasDetailsResponse data model.  

## Syntax  
  
```cpp
typedef struct PFMultiplayerServerBuildAliasDetailsResponse {  
    const char* aliasId;  
    const char* aliasName;  
    PFMultiplayerServerBuildSelectionCriterion const* const* buildSelectionCriteria;  
    uint32_t buildSelectionCriteriaCount;  
} PFMultiplayerServerBuildAliasDetailsResponse;  
```
  
### Members  
  
**`aliasId`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The GUID string alias Id of the alias to be created or updated.
  
**`aliasName`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The alias name.
  
**`buildSelectionCriteria`** &nbsp; [PFMultiplayerServerBuildSelectionCriterion](pfmultiplayerserverbuildselectioncriterion.md) const* const*  
*may be nullptr*  
  
(Optional) Array of build selection criteria.
  
**`buildSelectionCriteriaCount`** &nbsp; uint32_t  
  
Count of buildSelectionCriteria
  
  
## Requirements  
  
**Header:** PFMultiplayerServerTypes.h
  
## See also  
[PFMultiplayerServerTypes members](../pfmultiplayerservertypes_members.md)  

  
  
