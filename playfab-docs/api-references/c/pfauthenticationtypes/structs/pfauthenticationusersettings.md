---
author: jasonsandlin
title: "PFAuthenticationUserSettings"
description: "PFAuthenticationUserSettings data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFAuthenticationUserSettings  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfauthenticationtypes/structs/pfauthenticationusersettings)

PFAuthenticationUserSettings data model.  

## Syntax  
  
```cpp
typedef struct PFAuthenticationUserSettings {  
    bool gatherDeviceInfo;  
    bool gatherFocusInfo;  
    bool needsAttribution;  
} PFAuthenticationUserSettings;  
```
  
### Members  
  
**`gatherDeviceInfo`** &nbsp; bool  
  
Boolean for whether this player is eligible for gathering device info.
  
**`gatherFocusInfo`** &nbsp; bool  
  
Boolean for whether this player should report OnFocus play-time tracking.
  
**`needsAttribution`** &nbsp; bool  
  
Boolean for whether this player is eligible for ad tracking.
  
  
## Requirements  
  
**Header:** PFAuthenticationTypes.h
  
## See also  
[PFAuthenticationTypes members](../pfauthenticationtypes_members.md)  

  
  
