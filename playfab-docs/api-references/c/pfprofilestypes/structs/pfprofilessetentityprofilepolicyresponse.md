---
author: jasonsandlin
title: "PFProfilesSetEntityProfilePolicyResponse"
description: "PFProfilesSetEntityProfilePolicyResponse data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFProfilesSetEntityProfilePolicyResponse  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfprofilestypes/structs/pfprofilessetentityprofilepolicyresponse)

PFProfilesSetEntityProfilePolicyResponse data model.  

## Syntax  
  
```cpp
typedef struct PFProfilesSetEntityProfilePolicyResponse {  
    PFProfilesEntityPermissionStatement const* permissions;  
    uint32_t permissionsCount;  
} PFProfilesSetEntityProfilePolicyResponse;  
```
  
### Members  
  
**`permissions`** &nbsp; [PFProfilesEntityPermissionStatement](pfprofilesentitypermissionstatement.md) const*  
*may be nullptr*  
  
(Optional) The permissions that govern access to this entity profile and its properties. Only includes permissions set on this profile, not global statements from titles and namespaces.
  
**`permissionsCount`** &nbsp; uint32_t  
  
Count of permissions
  
  
## Requirements  
  
**Header:** PFProfilesTypes.h
  
## See also  
[PFProfilesTypes members](../pfprofilestypes_members.md)  

  
  
