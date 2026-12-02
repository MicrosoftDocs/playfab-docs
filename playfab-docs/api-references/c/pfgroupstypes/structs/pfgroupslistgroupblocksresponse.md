---
author: jasonsandlin
title: "PFGroupsListGroupBlocksResponse"
description: "PFGroupsListGroupBlocksResponse data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFGroupsListGroupBlocksResponse  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfgroupstypes/structs/pfgroupslistgroupblocksresponse)

PFGroupsListGroupBlocksResponse data model.  

## Syntax  
  
```cpp
typedef struct PFGroupsListGroupBlocksResponse {  
    PFGroupsGroupBlock const* blockedEntities;  
    uint32_t blockedEntitiesCount;  
} PFGroupsListGroupBlocksResponse;  
```
  
### Members  
  
**`blockedEntities`** &nbsp; [PFGroupsGroupBlock](pfgroupsgroupblock.md) const*  
*may be nullptr*  
  
(Optional) The requested list blocked entities.
  
**`blockedEntitiesCount`** &nbsp; uint32_t  
  
Count of blockedEntities
  
  
## Requirements  
  
**Header:** PFGroupsTypes.h
  
## See also  
[PFGroupsTypes members](../pfgroupstypes_members.md)  

  
  
