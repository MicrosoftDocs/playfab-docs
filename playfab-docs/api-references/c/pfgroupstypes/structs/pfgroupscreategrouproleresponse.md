---
author: jasonsandlin
title: "PFGroupsCreateGroupRoleResponse"
description: "PFGroupsCreateGroupRoleResponse data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFGroupsCreateGroupRoleResponse  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfgroupstypes/structs/pfgroupscreategrouproleresponse)

PFGroupsCreateGroupRoleResponse data model.  

## Syntax  
  
```cpp
typedef struct PFGroupsCreateGroupRoleResponse {  
    int32_t profileVersion;  
    const char* roleId;  
    const char* roleName;  
} PFGroupsCreateGroupRoleResponse;  
```
  
### Members  
  
**`profileVersion`** &nbsp; int32_t  
  
The current version of the group profile, can be used for concurrency control during updates.
  
**`roleId`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) ID for the role.
  
**`roleName`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The name of the role.
  
  
## Requirements  
  
**Header:** PFGroupsTypes.h
  
## See also  
[PFGroupsTypes members](../pfgroupstypes_members.md)  

  
  
