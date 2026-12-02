---
author: jasonsandlin
title: "PFMultiplayerServerPingQosServersResult"
description: "Aggregate result of PFMultiplayerServerPingQosServersAsync, with regions sorted by ascending latencyMs and unreachable regions listed at the end."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: "11/13/2026"
---

# PFMultiplayerServerPingQosServersResult  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfmultiplayerserverqos/structs/pfmultiplayerserverpingqosserversresult)

Aggregate result of PFMultiplayerServerPingQosServersAsync. Regions are sorted ascending by latencyMs; unreachable regions (latencyMs == UINT32_MAX) appear at the end.  

## Syntax  
  
```cpp
typedef struct PFMultiplayerServerPingQosServersResult {  
    uint32_t regionCount;  
    PFMultiplayerServerQosResult const* regions;  
} PFMultiplayerServerPingQosServersResult;  
```
  
### Members  
  
**`regionCount`** &nbsp; uint32_t  
  
Number of entries in the regions array.
  
**`regions`** &nbsp; [PFMultiplayerServerQosResult](pfmultiplayerserverqosresult.md) const*  
*may be nullptr*  
  
Sorted region results. NULL when regionCount is 0. Array of pointers (array-of-pointers convention used by all generated PlayFab C structures).
  
  
## Requirements  
  
**Header:** PFMultiplayerServerQoS.h
  
## See also  
[PFMultiplayerServerQoS members](../pfmultiplayerserverqos_members.md)  

  
  
