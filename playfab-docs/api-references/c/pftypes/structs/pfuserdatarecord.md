---
author: jasonsandlin
title: "PFUserDataRecord"
description: "PFUserDataRecord data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFUserDataRecord  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pftypes/structs/pfuserdatarecord)

PFUserDataRecord data model.  

## Syntax  
  
```cpp
typedef struct PFUserDataRecord {  
    time_t lastUpdated;  
    PFUserDataPermission const* permission;  
    const char* value;  
} PFUserDataRecord;  
```
  
### Members  
  
**`lastUpdated`** &nbsp; time_t  
  
Timestamp for when this data was last updated.
  
**`permission`** &nbsp; [PFUserDataPermission](../enums/pfuserdatapermission.md) const*  
*may be nullptr*  
  
(Optional) Indicates whether this data can be read by all users (public) or only the user (private). This is used for GetUserData requests being made by one player about another player.
  
**`value`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) Data stored for the specified user data key.
  
  
## Requirements  
  
**Header:** PFTypes.h
  
## See also  
[PFTypes members](../pftypes_members.md)  

  
  
