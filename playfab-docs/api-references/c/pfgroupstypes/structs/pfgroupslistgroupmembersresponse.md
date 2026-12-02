---
author: jasonsandlin
title: "PFGroupsListGroupMembersResponse"
description: "PFGroupsListGroupMembersResponse data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFGroupsListGroupMembersResponse  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfgroupstypes/structs/pfgroupslistgroupmembersresponse)

PFGroupsListGroupMembersResponse data model.  

## Syntax  
  
```cpp
typedef struct PFGroupsListGroupMembersResponse {  
    PFGroupsEntityMemberRole const* members;  
    uint32_t membersCount;  
} PFGroupsListGroupMembersResponse;  
```
  
### Members  
  
**`members`** &nbsp; [PFGroupsEntityMemberRole](pfgroupsentitymemberrole.md) const*  
*may be nullptr*  
  
(Optional) The requested list of roles and member entity IDs.
  
**`membersCount`** &nbsp; uint32_t  
  
Count of members
  
  
## Requirements  
  
**Header:** PFGroupsTypes.h
  
## See also  
[PFGroupsTypes members](../pfgroupstypes_members.md)  

  
  
