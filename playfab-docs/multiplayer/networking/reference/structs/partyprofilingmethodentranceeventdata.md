---
author: jdeweyMSFT
title: "PartyProfilingMethodEntranceEventData"
description: "Information specific to the *MethodEntrance* type of profiling event."
ms.author: jdewey
ms.topic: reference
ms.service: azure-playfab
ms.date: 03/11/2022
---

# PartyProfilingMethodEntranceEventData  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/multiplayer/networking/reference/structs/partyprofilingmethodentranceeventdata)

Information specific to the *MethodEntrance* type of profiling event.  

## Syntax  
  
```cpp
struct PartyProfilingMethodEntranceEventData {  
    PartyString methodName;  
}  
```
  
### Members  
  
**`methodName`** &nbsp; [PartyString](../typedefs.md)  
  
A string containing the fully qualified name of the method responsible for the callback.
  
  
## Requirements  
  
**Header:** Party.h
  
## See also  
[Party members](../party_members.md)  
[PartyProfilingMethodEntranceCallback](../callbacks/partyprofilingmethodentrancecallback.md)
  
  
