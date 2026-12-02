---
author: ScottMunroMS
title: "PartyXblThreadId"
description: "Threads that Party XBOX Live Helper library uses for internal purposes."
ms.author: scmunro
ms.topic: reference
ms.service: azure-playfab
ms.date: "11/13/2026"
---

# PartyXblThreadId  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/multiplayer/networking/xblreference/enums/partyxblthreadid)

Threads that Party XBOX Live Helper library uses for internal purposes.    

## Syntax  
  
```cpp
enum class PartyXblThreadId    
{  
    WebRequest = 0,  
}  
```  
  
## Constants  
  
| Constant | Description |
| --- | --- |
| WebRequest | Represents the Party XBOX Live Helper library internal web request threads.<br/><br/> The internal networking thread is driven from both network I/O and polling mechanisms. It wakes every 50 to 100 milliseconds or whenever network traffic is received. |  
  
  
## Requirements  
  
**Header:** PartyXboxLive.h

**Library:** PartyXboxLive.lib

**Supported platforms:** Windows PC, XBOX One family consoles, and XBOX Series X|S consoles, in the XBOX Game Development Kit (GDK). For the Party SDKs for other platforms, see [PlayFab Party SDKs](../../party-sdks.md).
  
## See also  
[PartyXboxLive members](../partyxboxlive_members.md)  
[PartyXblManager::GetThreadAffinityMask](../classes/PartyXblManager/methods/partyxblmanager_getthreadaffinitymask.md)  
[PartyXblManager::SetThreadAffinityMask](../classes/PartyXblManager/methods/partyxblmanager_setthreadaffinitymask.md)
  
  
