---
author: jasonsandlin
title: "PFGroupsListMembershipOpportunitiesResponse"
description: "PFGroupsListMembershipOpportunitiesResponse data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFGroupsListMembershipOpportunitiesResponse  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfgroupstypes/structs/pfgroupslistmembershipopportunitiesresponse)

PFGroupsListMembershipOpportunitiesResponse data model.  

## Syntax  
  
```cpp
typedef struct PFGroupsListMembershipOpportunitiesResponse {  
    PFGroupsGroupApplication const* applications;  
    uint32_t applicationsCount;  
    PFGroupsGroupInvitation const* invitations;  
    uint32_t invitationsCount;  
} PFGroupsListMembershipOpportunitiesResponse;  
```
  
### Members  
  
**`applications`** &nbsp; [PFGroupsGroupApplication](pfgroupsgroupapplication.md) const*  
*may be nullptr*  
  
(Optional) The requested list of group applications.
  
**`applicationsCount`** &nbsp; uint32_t  
  
Count of applications
  
**`invitations`** &nbsp; [PFGroupsGroupInvitation](pfgroupsgroupinvitation.md) const*  
*may be nullptr*  
  
(Optional) The requested list of group invitations.
  
**`invitationsCount`** &nbsp; uint32_t  
  
Count of invitations
  
  
## Requirements  
  
**Header:** PFGroupsTypes.h
  
## See also  
[PFGroupsTypes members](../pfgroupstypes_members.md)  

  
  
