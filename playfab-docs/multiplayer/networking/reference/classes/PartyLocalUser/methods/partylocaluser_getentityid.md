---
author: jdeweyMSFT
title: "PartyLocalUser::GetEntityId"
description: Gets the PlayFab Entity ID associated with this local user.
ms.author: jdewey
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/08/2019
---

# PartyLocalUser::GetEntityId  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/multiplayer/networking/reference/classes/PartyLocalUser/methods/partylocaluser_getentityid)

Gets the PlayFab Entity ID associated with this local user.  

## Syntax  
  
```cpp
PartyError GetEntityId(  
    PartyString* entityId  
)  
```  
  
### Parameters  
  
**`entityId`** &nbsp; [PartyString*](../../../typedefs.md)  
*library-allocated output*  
  
The output Entity ID of the user.  
  
  
### Return value  
PartyError
  
```c_partyErrorSuccess``` if the call succeeded or an error code otherwise. The human-readable form of the error code can be retrieved via [PartyManager::GetErrorMessage()](../../PartyManager/methods/partymanager_geterrormessage.md).
  
## Remarks  
  
The retrieved PlayFab Entity ID is identical to the Entity ID provided by the title via [PartyManager::CreateLocalUser()](../../PartyManager/methods/partymanager_createlocaluser.md) or [PartyManager::CreateLocalUserWithEntityType()](../../PartyManager/methods/partymanager_createlocaluserwithentitytype.md). This is also the same value as the one found in the *id* field of a ```PFEntityKey``` structure representing the entity. The value returned from [GetEntityType()](partylocaluser_getentitytype.md) would represent the other half of a ```PFEntityKey```. <br /><br /> The memory for the Entity ID string remains valid for the life of the local user, which is until its [PartyDestroyLocalUserCompletedStateChange](../../../structs/partydestroylocalusercompletedstatechange.md) has been provided via [PartyManager::StartProcessingStateChanges()](../../PartyManager/methods/partymanager_startprocessingstatechanges.md) and all state changes referencing the local user have been returned to [PartyManager::FinishProcessingStateChanges()](../../PartyManager/methods/partymanager_finishprocessingstatechanges.md).
  
## Requirements  
  
**Header:** Party.h
  
## See also  
[PartyLocalUser](../partylocaluser.md)  
[PartyLocalUser::GetEntityType](partylocaluser_getentitytype.md)  
[PartyManager::CreateLocalUser](../../PartyManager/methods/partymanager_createlocaluser.md)  
[PartyManager::CreateLocalUserWithEntityType](../../PartyManager/methods/partymanager_createlocaluserwithentitytype.md)
  
  
