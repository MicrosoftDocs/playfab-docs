---
author: jasonsandlin
title: "PFGroupsGroupBlock"
description: "PFGroupsGroupBlock data model. Describes an entity that is blocked from joining a group."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFGroupsGroupBlock  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfgroupstypes/structs/pfgroupsgroupblock)

PFGroupsGroupBlock data model. Describes an entity that is blocked from joining a group.  

## Syntax  
  
```cpp
typedef struct PFGroupsGroupBlock {  
    PFGroupsEntityWithLineage const* entity;  
    PFEntityKey const* group;  
} PFGroupsGroupBlock;  
```
  
### Members  
  
**`entity`** &nbsp; [PFGroupsEntityWithLineage](pfgroupsentitywithlineage.md) const*  
*may be nullptr*  
  
(Optional) The entity that is blocked.
  
**`group`** &nbsp; [PFEntityKey](../../pftypes/structs/pfentitykey-c.md) const*  
  
ID of the group that the entity is blocked from.
  
  
## Requirements  
  
**Header:** PFGroupsTypes.h
  
## See also  
[PFGroupsTypes members](../pfgroupstypes_members.md)  

  
  
