---
author: jdeweyMSFT
title: "PartyManager::SetOption"
description: Configures an option to fine-tune Party library functionality.
ms.author: jdewey
ms.topic: reference
ms.service: azure-playfab
ms.date: "11/13/2026"
---

# PartyManager::SetOption  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/multiplayer/networking/reference/classes/PartyManager/methods/partymanager_setoption)

Configures an option to fine-tune Party library functionality.  

## Syntax  
  
```cpp
static PartyError SetOption(  
    void* object,  
    PartyOption option,  
    const void* value  
)  
```  
  
### Parameters  
  
**`object`** &nbsp; void*  
*optional*  
  
The Party library object that may be required as context for different [PartyOption](../../../enums/partyoption.md) values.  
  
**`option`** &nbsp; [PartyOption](../../../enums/partyoption.md)  
  
The Party library option to configure.  
  
**`value`** &nbsp; void*  
*optional*  
  
A pointer to the value used to override `option`. If `value` is null, the option will be reset to its default value.  
  
  
### Return value  
PartyError
  
```c_partyErrorSuccess``` if the call succeeded or an error code otherwise.
  
  
## Requirements  
  
**Header:** Party.h
  
## See also  
[PartyManager](../partymanager.md)  
[PartyOption](../../../enums/partyoption.md)  
[PartyManager::GetOption](partymanager_getoption.md)
  
  
