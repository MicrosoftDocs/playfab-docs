---
author: jasonsandlin
title: "PFGroupsListGroupApplicationsResponse"
description: "PFGroupsListGroupApplicationsResponse data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFGroupsListGroupApplicationsResponse  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfgroupstypes/structs/pfgroupslistgroupapplicationsresponse)

PFGroupsListGroupApplicationsResponse data model.  

## Syntax  
  
```cpp
typedef struct PFGroupsListGroupApplicationsResponse {  
    PFGroupsGroupApplication const* applications;  
    uint32_t applicationsCount;  
} PFGroupsListGroupApplicationsResponse;  
```
  
### Members  
  
**`applications`** &nbsp; [PFGroupsGroupApplication](pfgroupsgroupapplication.md) const*  
*may be nullptr*  
  
(Optional) The requested list of applications to the group.
  
**`applicationsCount`** &nbsp; uint32_t  
  
Count of applications
  
  
## Requirements  
  
**Header:** PFGroupsTypes.h
  
## See also  
[PFGroupsTypes members](../pfgroupstypes_members.md)  

  
  
