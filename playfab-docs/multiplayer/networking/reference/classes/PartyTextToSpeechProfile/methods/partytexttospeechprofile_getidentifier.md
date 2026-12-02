---
author: jdeweyMSFT
title: "PartyTextToSpeechProfile::GetIdentifier"
description: Gets the unique identifier associated with this profile.
ms.author: jdewey
ms.topic: reference
ms.service: azure-playfab
ms.date: 08/05/2020
---

# PartyTextToSpeechProfile::GetIdentifier  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/multiplayer/networking/reference/classes/PartyTextToSpeechProfile/methods/partytexttospeechprofile_getidentifier)

Gets the unique identifier associated with this profile.  

## Syntax  
  
```cpp
PartyError GetIdentifier(  
    PartyString* identifier  
)  
```  
  
### Parameters  
  
**`identifier`** &nbsp; [PartyString*](../../../typedefs.md)  
*library-allocated output*  
  
The output unique identifier. The memory for the string remains valid for the lifetime of the profile.  
  
  
### Return value  
PartyError
  
```c_partyErrorSuccess``` if the call succeeded or an error code otherwise. The human-readable form of the error code can be retrieved via [PartyManager::GetErrorMessage()](../../PartyManager/methods/partymanager_geterrormessage.md).
  
  
## Requirements  
  
**Header:** Party.h
  
## See also  
[PartyTextToSpeechProfile](../partytexttospeechprofile.md)  
[PartyLocalChatControl::SetTextToSpeechProfile](../../PartyLocalChatControl/methods/partylocalchatcontrol_settexttospeechprofile.md)
  
  
