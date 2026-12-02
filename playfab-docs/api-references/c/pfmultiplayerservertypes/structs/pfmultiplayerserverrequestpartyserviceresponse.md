---
author: jasonsandlin
title: "PFMultiplayerServerRequestPartyServiceResponse"
description: "PFMultiplayerServerRequestPartyServiceResponse data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: "11/13/2026"
---

# PFMultiplayerServerRequestPartyServiceResponse  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfmultiplayerservertypes/structs/pfmultiplayerserverrequestpartyserviceresponse)

PFMultiplayerServerRequestPartyServiceResponse data model.  

## Syntax  
  
```cpp
typedef struct PFMultiplayerServerRequestPartyServiceResponse {  
    const char* invitationId;  
    const char* partyId;  
    const char* region;  
    const char* serializedNetworkDescriptor;  
} PFMultiplayerServerRequestPartyServiceResponse;  
```
  
### Members  
  
**`invitationId`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The invitation identifier supplied in the PartyInvitationConfiguration, or the PlayFab-generated GUID if none was supplied.
  
**`partyId`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The GUID string party ID of the party session.
  
**`region`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The region the party session is located in.
  
**`serializedNetworkDescriptor`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) A base-64 encoded string containing the serialized network descriptor for this party.
  
  
## Requirements  
  
**Header:** PFMultiplayerServerTypes.h
  
## See also  
[PFMultiplayerServerTypes members](../pfmultiplayerservertypes_members.md)  

  
  
