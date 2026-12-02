---
author: jdeweyMSFT
title: "PartyLocalChatAudioOutputChangedStateChange"
description: "Information specific to the *LocalChatAudioOutputChanged* type of state change."
ms.author: jdewey
ms.topic: reference
ms.service: azure-playfab
ms.date: 04/21/2022
---

# PartyLocalChatAudioOutputChangedStateChange  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/multiplayer/networking/reference/structs/partylocalchataudiooutputchangedstatechange)

Information specific to the *LocalChatAudioOutputChanged* type of state change.  

## Syntax  
  
```cpp
struct PartyLocalChatAudioOutputChangedStateChange : PartyStateChange {  
    PartyLocalChatControl* localChatControl;  
    PartyAudioOutputState state;  
    PartyError errorDetail;  
}  
```
  
### Members  
  
**`localChatControl`** &nbsp; [PartyLocalChatControl](../classes/PartyLocalChatControl/partylocalchatcontrol.md)*  
  
The local chat control which had an audio output state change.
  
**`state`** &nbsp; [PartyAudioOutputState](../enums/partyaudiooutputstate.md)  
  
Indicates the new state of the audio output associated with the chat control.
  
**`errorDetail`** &nbsp; PartyError  
  
A diagnostic value providing additional troubleshooting information regarding any potential error condition.
  
The human-readable form of this error detail can be retrieved via [PartyManager::GetErrorMessage()](../classes/PartyManager/methods/partymanager_geterrormessage.md).
  
  
## Requirements  
  
**Header:** Party.h
  
## See also  
[Party members](../party_members.md)  
[PartyLocalChatControl::SetAudioOutput](../classes/PartyLocalChatControl/methods/partylocalchatcontrol_setaudiooutput.md)
  
  
