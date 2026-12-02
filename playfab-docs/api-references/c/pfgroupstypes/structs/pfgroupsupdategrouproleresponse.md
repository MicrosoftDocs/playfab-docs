---
author: jasonsandlin
title: "PFGroupsUpdateGroupRoleResponse"
description: "PFGroupsUpdateGroupRoleResponse data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFGroupsUpdateGroupRoleResponse  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfgroupstypes/structs/pfgroupsupdategrouproleresponse)

PFGroupsUpdateGroupRoleResponse data model.  

## Syntax  
  
```cpp
typedef struct PFGroupsUpdateGroupRoleResponse {  
    const char* operationReason;  
    int32_t profileVersion;  
    PFOperationTypes const* setResult;  
} PFGroupsUpdateGroupRoleResponse;  
```
  
### Members  
  
**`operationReason`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) Optional reason to explain why the operation was the result that it was.
  
**`profileVersion`** &nbsp; int32_t  
  
New version of the role data.
  
**`setResult`** &nbsp; [PFOperationTypes](../../pftypes/enums/pfoperationtypes.md) const*  
*may be nullptr*  
  
(Optional) Indicates which operation was completed, either Created, Updated, Deleted or None.
  
  
## Requirements  
  
**Header:** PFGroupsTypes.h
  
## See also  
[PFGroupsTypes members](../pfgroupstypes_members.md)  

  
  
