---
author: jasonsandlin
title: "PFGroupsApplyToGroupResponse"
description: "PFGroupsApplyToGroupResponse data model. Describes an application to join a group."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFGroupsApplyToGroupResponse  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfgroupstypes/structs/pfgroupsapplytogroupresponse)

PFGroupsApplyToGroupResponse data model. Describes an application to join a group.  

## Syntax  
  
```cpp
typedef struct PFGroupsApplyToGroupResponse {  
    PFGroupsEntityWithLineage const* entity;  
    time_t expires;  
    PFEntityKey const* group;  
} PFGroupsApplyToGroupResponse;  
```
  
### Members  
  
**`entity`** &nbsp; [PFGroupsEntityWithLineage](pfgroupsentitywithlineage.md) const*  
*may be nullptr*  
  
(Optional) Type of entity that requested membership.
  
**`expires`** &nbsp; time_t  
  
When the application to join will expire and be deleted.
  
**`group`** &nbsp; [PFEntityKey](../../pftypes/structs/pfentitykey-c.md) const*  
*may be nullptr*  
  
(Optional) ID of the group that the entity requesting membership to.
  
  
## Requirements  
  
**Header:** PFGroupsTypes.h
  
## See also  
[PFGroupsTypes members](../pfgroupstypes_members.md)  

  
  
