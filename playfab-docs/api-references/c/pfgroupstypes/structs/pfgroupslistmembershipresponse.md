---
author: jasonsandlin
title: "PFGroupsListMembershipResponse"
description: "PFGroupsListMembershipResponse data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFGroupsListMembershipResponse  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfgroupstypes/structs/pfgroupslistmembershipresponse)

PFGroupsListMembershipResponse data model.  

## Syntax  
  
```cpp
typedef struct PFGroupsListMembershipResponse {  
    PFGroupsGroupWithRoles const* groups;  
    uint32_t groupsCount;  
} PFGroupsListMembershipResponse;  
```
  
### Members  
  
**`groups`** &nbsp; [PFGroupsGroupWithRoles](pfgroupsgroupwithroles.md) const*  
*may be nullptr*  
  
(Optional) The list of groups.
  
**`groupsCount`** &nbsp; uint32_t  
  
Count of groups
  
  
## Requirements  
  
**Header:** PFGroupsTypes.h
  
## See also  
[PFGroupsTypes members](../pfgroupstypes_members.md)  

  
  
