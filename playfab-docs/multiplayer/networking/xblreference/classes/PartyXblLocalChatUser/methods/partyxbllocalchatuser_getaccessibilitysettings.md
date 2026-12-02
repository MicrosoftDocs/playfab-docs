---
author: ScottMunroMS
title: "PartyXblLocalChatUser::GetAccessibilitySettings"
description: Returns the accessibility settings associated with this chat user.
ms.author: scmunro
ms.topic: reference
ms.service: azure-playfab
ms.date: "11/13/2026"
---

# PartyXblLocalChatUser::GetAccessibilitySettings  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/multiplayer/networking/xblreference/classes/PartyXblLocalChatUser/methods/partyxbllocalchatuser_getaccessibilitysettings)

Returns the accessibility settings associated with this chat user.  

## Syntax  
  
```cpp
PartyError GetAccessibilitySettings(  
    PartyXblAccessibilitySettings* settings  
)  
```  
  
### Parameters  
  
**`settings`** &nbsp; [PartyXblAccessibilitySettings*](../../../structs/partyxblaccessibilitysettings.md)  
*output*  
  
The output accessibility settings.  
  
  
### Return value  
PartyError
  
```c_partyErrorSuccess``` if the call succeeded or an error code otherwise. The human-readable form of the error code can be retrieved via [PartyXblManager::GetErrorMessage()](../../PartyXblManager/methods/partyxblmanager_geterrormessage.md).
  
## Remarks  
  
This function will fail until a [PartyXblCreateLocalChatUserCompletedStateChange](../../../structs/partyxblcreatelocalchatusercompletedstatechange.md) is provided by [PartyXblManager::StartProcessingStateChanges()](../../PartyXblManager/methods/partyxblmanager_startprocessingstatechanges.md).
  
## Requirements  
  
**Header:** PartyXboxLive.h

**Library:** PartyXboxLive.lib

**Supported platforms:** Windows PC, XBOX One family consoles, and XBOX Series X|S consoles, in the XBOX Game Development Kit (GDK). For the Party SDKs for other platforms, see [PlayFab Party SDKs](../../../../party-sdks.md).
  
## See also  
[PartyXblLocalChatUser](../partyxbllocalchatuser.md)  
[PartyXblCreateLocalChatUserCompletedStateChange](../../../structs/partyxblcreatelocalchatusercompletedstatechange.md)
  
  
