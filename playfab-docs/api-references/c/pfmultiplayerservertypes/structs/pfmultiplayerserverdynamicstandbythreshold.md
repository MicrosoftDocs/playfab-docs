---
author: jasonsandlin
title: "PFMultiplayerServerDynamicStandbyThreshold"
description: "PFMultiplayerServerDynamicStandbyThreshold data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFMultiplayerServerDynamicStandbyThreshold  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfmultiplayerservertypes/structs/pfmultiplayerserverdynamicstandbythreshold)

PFMultiplayerServerDynamicStandbyThreshold data model.  

## Syntax  
  
```cpp
typedef struct PFMultiplayerServerDynamicStandbyThreshold {  
    double multiplier;  
    double triggerThresholdPercentage;  
} PFMultiplayerServerDynamicStandbyThreshold;  
```
  
### Members  
  
**`multiplier`** &nbsp; double  
  
When the trigger threshold is reached, multiply by this value.
  
**`triggerThresholdPercentage`** &nbsp; double  
  
The multiplier will be applied when the actual standby divided by target standby floor is less than this value.
  
  
## Requirements  
  
**Header:** PFMultiplayerServerTypes.h
  
## See also  
[PFMultiplayerServerTypes members](../pfmultiplayerservertypes_members.md)  

  
  
