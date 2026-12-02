---
author: jdeweyMSFT
title: "PartyInvitationRevocability"
description: "Options for who may revoke an invitation."
ms.author: jdewey
ms.topic: reference
ms.service: azure-playfab
ms.date: 04/07/2021
---

# PartyInvitationRevocability  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/multiplayer/networking/reference/enums/partyinvitationrevocability)

Options for who may revoke an invitation.    

## Syntax  
  
```cpp
enum class PartyInvitationRevocability    
{  
    Creator = 0,  
    Anyone = 1,  
}  
```  
  
## Constants  
  
| Constant | Description |
| --- | --- |
| Creator | The invitation may only be revoked by the PartyLocalUser that created the invitation. |  
| Anyone | The invitation may be revoked by any authenticated user in the network. |  
  
  
## Requirements  
  
**Header:** Party.h
  
## See also  
[Party members](../party_members.md)  
[PartyNetwork::RevokeInvitation](../classes/PartyNetwork/methods/partynetwork_revokeinvitation.md)  
[PartyInvitation](../classes/PartyInvitation/partyinvitation.md)  
[PartyLocalUser](../classes/PartyLocalUser/partylocaluser.md)
  
  
