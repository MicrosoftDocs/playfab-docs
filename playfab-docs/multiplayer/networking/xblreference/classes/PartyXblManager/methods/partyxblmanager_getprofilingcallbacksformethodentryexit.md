---
author: ScottMunroMS
title: "PartyXblManager::GetProfilingCallbacksForMethodEntryExit"
description: Retrieves the profiling event callbacks the Party XBOX Live library is configured to use when entering or exiting instrumented methods.
ms.author: scmunro
ms.topic: reference
ms.service: azure-playfab
ms.date: "11/13/2026"
---

# PartyXblManager::GetProfilingCallbacksForMethodEntryExit  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/multiplayer/networking/xblreference/classes/PartyXblManager/methods/partyxblmanager_getprofilingcallbacksformethodentryexit)

Retrieves the profiling event callbacks the Party XBOX Live library is configured to use when entering or exiting instrumented methods.  

## Syntax  
  
```cpp
static PartyError GetProfilingCallbacksForMethodEntryExit(  
    PartyProfilingMethodEntranceCallback* profilingMethodEntranceCallback,  
    PartyProfilingMethodExitCallback* profilingMethodExitCallback  
)  
```  
  
### Parameters  
  
**`profilingMethodEntranceCallback`** &nbsp; PartyProfilingMethodEntranceCallback*  
*library-allocated output, may return nullptr*  
  
A pointer to the callback made when the Party XBOX Live library enters an internal method which is instrumented for profiling.  
  
**`profilingMethodExitCallback`** &nbsp; PartyProfilingMethodExitCallback*  
*library-allocated output, may return nullptr*  
  
A pointer to the callback made when the Party XBOX Live library is about to exit an internal method which is instrumented for profiling.  
  
  
### Return value  
PartyError
  
```c_partyErrorSuccess``` if the call succeeded or an error code otherwise. The human-readable form of the error code can be retrieved via [GetErrorMessage()](partyxblmanager_geterrormessage.md).
  
## Remarks  
  
This method retrieves the profiling callback functions the Party Xbox Live library is calling for the instrumented event types. <br /><br /> A callback equal to ```nullptr``` indicates that the Party Xbox Live library will not make any profiling callbacks for that event type.
  
## Requirements  
  
**Header:** PartyXboxLive.h

**Library:** PartyXboxLive.lib

**Supported platforms:** Windows PC, XBOX One family consoles, and XBOX Series X|S consoles, in the XBOX Game Development Kit (GDK). For the Party SDKs for other platforms, see [PlayFab Party SDKs](../../../../party-sdks.md).
  
## See also  
[PartyXblManager](../partyxblmanager.md)  
[PartyXblManager::SetProfilingCallbacksForMethodEntryExit](partyxblmanager_setprofilingcallbacksformethodentryexit.md)
  
  
