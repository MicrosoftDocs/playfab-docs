---
author: ScottMunroMS
title: "PartyXblManager::SetProfilingCallbacksForMethodEntryExit"
description: Optionally configures the profiling event callbacks the Party XBOX Live library will make when entering or exiting instrumented methods.
ms.author: scmunro
ms.topic: reference
ms.service: azure-playfab
ms.date: "11/13/2026"
---

# PartyXblManager::SetProfilingCallbacksForMethodEntryExit  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/multiplayer/networking/xblreference/classes/PartyXblManager/methods/partyxblmanager_setprofilingcallbacksformethodentryexit)

Optionally configures the profiling event callbacks the Party XBOX Live library will make when entering or exiting instrumented methods.  

## Syntax  
  
```cpp
static PartyError SetProfilingCallbacksForMethodEntryExit(  
    PartyProfilingMethodEntranceCallback profilingMethodEntranceCallback,  
    PartyProfilingMethodExitCallback profilingMethodExitCallback  
)  
```  
  
### Parameters  
  
**`profilingMethodEntranceCallback`** &nbsp; PartyProfilingMethodEntranceCallback  
*optional*  
  
The callback to be made when the Party XBOX Live library enters an internal method which is instrumented for profiling.  
  
**`profilingMethodExitCallback`** &nbsp; PartyProfilingMethodExitCallback  
*optional*  
  
The callback to be made when the Party XBOX Live library is about to exit an internal method which is instrumented for profiling.  
  
  
### Return value  
PartyError
  
```c_partyErrorSuccess``` if the call succeeded or an error code otherwise. The human-readable form of the error code can be retrieved via [GetErrorMessage()](partyxblmanager_geterrormessage.md).
  
## Remarks  
  
This method allows the title to install custom profiling callback functions in order to record and visualize Party Xbox Live library performance metrics in external profiling tools. <br /><br /> This method can only be called when the Party Xbox Live library is uninitialized. Calling while Party Xbox Live is initialized will fail and return an error.   <br /><br /> Setting an optional callback equal to ```nullptr``` will cause the Party Xbox Live library to not make any profiling callbacks for that event type.   <br /><br /> In order to minimize the impact of profiling on title performance, callbacks for these events should be kept as lightweight as possible, as they are expected to fire hundreds or thousands of times per second.
  
## Requirements  
  
**Header:** PartyXboxLive.h

**Library:** PartyXboxLive.lib

**Supported platforms:** Windows PC, XBOX One family consoles, and XBOX Series X|S consoles, in the XBOX Game Development Kit (GDK). For the Party SDKs for other platforms, see [PlayFab Party SDKs](../../../../party-sdks.md).
  
## See also  
[PartyXblManager](../partyxblmanager.md)  
[PartyXblManager::GetProfilingCallbacksForMethodEntryExit](partyxblmanager_getprofilingcallbacksformethodentryexit.md)
  
  
