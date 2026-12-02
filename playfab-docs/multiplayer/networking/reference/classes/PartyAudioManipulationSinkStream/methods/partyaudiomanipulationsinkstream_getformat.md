---
author: jdeweyMSFT
title: "PartyAudioManipulationSinkStream::GetFormat"
description: Retrieves the format of the buffers that will be submitted to [PartyAudioManipulationSinkStream::SubmitBuffer()](partyaudiomanipulationsinkstream_submitbuffer.md).
ms.author: jdewey
ms.topic: reference
ms.service: azure-playfab
ms.date: 02/13/2020
---

# PartyAudioManipulationSinkStream::GetFormat  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/multiplayer/networking/reference/classes/PartyAudioManipulationSinkStream/methods/partyaudiomanipulationsinkstream_getformat)

Retrieves the format of the buffers that will be submitted to [PartyAudioManipulationSinkStream::SubmitBuffer()](partyaudiomanipulationsinkstream_submitbuffer.md).  

## Syntax  
  
```cpp
PartyError GetFormat(  
    PartyAudioFormat* format  
)  
```  
  
### Parameters  
  
**`format`** &nbsp; [PartyAudioFormat*](../../../structs/partyaudioformat.md)  
*output*  
  
The format of the buffers that will be submitted to [PartyAudioManipulationSinkStream::SubmitBuffer()](partyaudiomanipulationsinkstream_submitbuffer.md).  
  
  
### Return value  
PartyError
  
```c_partyErrorSuccess``` if the call succeeded or an error code otherwise. The human-readable form of the error code can be retrieved via [PartyManager::GetErrorMessage()](../../PartyManager/methods/partymanager_geterrormessage.md).
  
## Remarks  
  
If a format is specified in the configuration provided by [PartyAudioManipulationSinkStream::GetConfiguration()](partyaudiomanipulationsinkstream_getconfiguration.md), this format will match. Otherwise, this format will be the most efficient format automatically selected by the library.
  
## Requirements  
  
**Header:** Party.h
  
## See also  
[PartyAudioManipulationSinkStream](../partyaudiomanipulationsinkstream.md)  
[PartyLocalChatControl::ConfigureAudioManipulationCaptureStream](../../PartyLocalChatControl/methods/partylocalchatcontrol_configureaudiomanipulationcapturestream.md)  
[PartyLocalChatControl::ConfigureAudioManipulationRenderStream](../../PartyLocalChatControl/methods/partylocalchatcontrol_configureaudiomanipulationrenderstream.md)  
[PartyAudioManipulationSinkStream::SubmitBuffer](partyaudiomanipulationsinkstream_submitbuffer.md)  
[PartyAudioManipulationSinkStream::GetConfiguration](partyaudiomanipulationsinkstream_getconfiguration.md)
  
  
