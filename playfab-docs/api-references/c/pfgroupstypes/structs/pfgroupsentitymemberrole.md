---
author: jasonsandlin
title: "PFGroupsEntityMemberRole"
description: "PFGroupsEntityMemberRole data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFGroupsEntityMemberRole  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfgroupstypes/structs/pfgroupsentitymemberrole)

PFGroupsEntityMemberRole data model.  

## Syntax  
  
```cpp
typedef struct PFGroupsEntityMemberRole {  
    PFGroupsEntityWithLineage const* members;  
    uint32_t membersCount;  
    const char* roleId;  
    const char* roleName;  
} PFGroupsEntityMemberRole;  
```
  
### Members  
  
**`members`** &nbsp; [PFGroupsEntityWithLineage](pfgroupsentitywithlineage.md) const*  
*may be nullptr*  
  
(Optional) The list of members in the role.
  
**`membersCount`** &nbsp; uint32_t  
  
Count of members
  
**`roleId`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The ID of the role.
  
**`roleName`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The name of the role.
  
  
## Requirements  
  
**Header:** PFGroupsTypes.h
  
## See also  
[PFGroupsTypes members](../pfgroupstypes_members.md)  

  
  
