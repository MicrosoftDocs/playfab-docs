---
author: jdeweyMSFT
title: "PartyManager::Cleanup"
description: Immediately reclaims all resources associated with all Party library objects.
ms.author: jdewey
ms.topic: reference
ms.service: azure-playfab
ms.date: "11/13/2026"
---

# PartyManager::Cleanup  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/multiplayer/networking/reference/classes/PartyManager/methods/partymanager_cleanup)

Immediately reclaims all resources associated with all Party library objects.  

## Syntax  
  
```cpp
PartyError Cleanup(  
)  
```  
  
### Parameters  
  
This method has no parameters.
  
### Return value  
PartyError
  
```c_partyErrorSuccess``` if the call succeeded or an error code otherwise. The human-readable form of the error code can be retrieved via [GetErrorMessage()](partymanager_geterrormessage.md).
  
## Remarks  
  
If local users were participating in a PartyNetwork, they're removed ungracefully (it appears to remote devices as if network connectivity to this device is lost), so best practice is to call [PartyNetwork::LeaveNetwork()](../../PartyNetwork/methods/partynetwork_leavenetwork.md) first on all networks returned from a call to [GetNetworks()](partymanager_getnetworks.md) and wait for the corresponding [PartyLeaveNetworkCompletedStateChange](../../../structs/partyleavenetworkcompletedstatechange.md) to have the local users exit any existing PartyNetworks gracefully. <br /><br /> This method isn't thread-safe and may not be called concurrently with other non-static Party library methods. After calling this method, all Party library state is invalidated.   <br /><br /> Games that use the XBOX Game Development Kit (GDK) version of the Party library must listen for app state notifications through the `RegisterAppStateChangeNotification` API. When the app is suspended, the game must call PartyManager::Cleanup(). When the app is resumed, the game must wait for the networking stack to be ready and then reinitialize the Party library by calling PartyManager::Initialize().   <br /><br /> Every call to [Initialize()](partymanager_initialize.md) should have a corresponding Cleanup() call.
  
## Requirements  
  
**Header:** Party.h
  
## See also  
[PartyManager](../partymanager.md)  
[PartyManager::Initialize](partymanager_initialize.md)  
[PartyNetwork::LeaveNetwork](../../PartyNetwork/methods/partynetwork_leavenetwork.md)  
[PartyManager::GetNetworks](partymanager_getnetworks.md)
  
  
