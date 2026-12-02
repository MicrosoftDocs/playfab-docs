---
author: jasonsandlin
title: "PFMultiplayerServerCurrentServerStats"
description: "PFMultiplayerServerCurrentServerStats data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFMultiplayerServerCurrentServerStats  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfmultiplayerservertypes/structs/pfmultiplayerservercurrentserverstats)

PFMultiplayerServerCurrentServerStats data model.  

## Syntax  
  
```cpp
typedef struct PFMultiplayerServerCurrentServerStats {  
    int32_t active;  
    int32_t propping;  
    int32_t standingBy;  
    int32_t total;  
} PFMultiplayerServerCurrentServerStats;  
```
  
### Members  
  
**`active`** &nbsp; int32_t  
  
The number of active multiplayer servers.
  
**`propping`** &nbsp; int32_t  
  
The number of multiplayer servers still downloading game resources (such as assets).
  
**`standingBy`** &nbsp; int32_t  
  
The number of standingby multiplayer servers.
  
**`total`** &nbsp; int32_t  
  
The total number of multiplayer servers.
  
  
## Requirements  
  
**Header:** PFMultiplayerServerTypes.h
  
## See also  
[PFMultiplayerServerTypes members](../pfmultiplayerservertypes_members.md)  

  
  
