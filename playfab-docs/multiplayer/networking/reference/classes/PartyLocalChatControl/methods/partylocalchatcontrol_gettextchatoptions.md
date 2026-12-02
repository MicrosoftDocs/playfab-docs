---
author: jdeweyMSFT
title: "PartyLocalChatControl::GetTextChatOptions"
description: Provides the text chat options associated with text chat for this chat control.
ms.author: jdewey
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/08/2019
---

# PartyLocalChatControl::GetTextChatOptions  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/multiplayer/networking/reference/classes/PartyLocalChatControl/methods/partylocalchatcontrol_gettextchatoptions)

Provides the text chat options associated with text chat for this chat control.  

## Syntax  
  
```cpp
PartyError GetTextChatOptions(  
    PartyTextChatOptions* options  
)  
```  
  
### Parameters  
  
**`options`** &nbsp; [PartyTextChatOptions*](../../../enums/partytextchatoptions.md)  
*output*  
  
Options associated with text chat.  
  
  
### Return value  
PartyError
  
```c_partyErrorSuccess``` if the call succeeded or an error code otherwise. The human-readable form of the error code can be retrieved via [PartyManager::GetErrorMessage()](../../PartyManager/methods/partymanager_geterrormessage.md).
  
  
## Requirements  
  
**Header:** Party.h
  
## See also  
[PartyLocalChatControl](../partylocalchatcontrol.md)  

  
  
