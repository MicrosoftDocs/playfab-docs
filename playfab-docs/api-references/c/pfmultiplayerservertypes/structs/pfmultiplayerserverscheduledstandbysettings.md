---
author: jasonsandlin
title: "PFMultiplayerServerScheduledStandbySettings"
description: "PFMultiplayerServerScheduledStandbySettings data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: "11/13/2026"
---

# PFMultiplayerServerScheduledStandbySettings  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfmultiplayerservertypes/structs/pfmultiplayerserverscheduledstandbysettings)

PFMultiplayerServerScheduledStandbySettings data model.  

## Syntax  
  
```cpp
typedef struct PFMultiplayerServerScheduledStandbySettings {  
    bool isEnabled;  
    PFMultiplayerServerSchedule const* const* scheduleList;  
    uint32_t scheduleListCount;  
} PFMultiplayerServerScheduledStandbySettings;  
```
  
### Members  
  
**`isEnabled`** &nbsp; bool  
  
When true, scheduled standby will be enabled.
  
**`scheduleList`** &nbsp; [PFMultiplayerServerSchedule](pfmultiplayerserverschedule.md) const* const*  
*may be nullptr*  
  
(Optional) A list of non-overlapping schedules.
  
**`scheduleListCount`** &nbsp; uint32_t  
  
Count of scheduleList
  
  
## Requirements  
  
**Header:** PFMultiplayerServerTypes.h
  
## See also  
[PFMultiplayerServerTypes members](../pfmultiplayerservertypes_members.md)  

  
  
