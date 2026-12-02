---
author: ScottMunroMS
title: "PartyXblManager::CompleteGetTokenAndSignatureRequest"
description: Completes a GetTokenAndSignature operation.
ms.author: scmunro
ms.topic: reference
ms.service: azure-playfab
ms.date: "11/13/2026"
---

# PartyXblManager::CompleteGetTokenAndSignatureRequest  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/multiplayer/networking/xblreference/classes/PartyXblManager/methods/partyxblmanager_completegettokenandsignaturerequest)

Completes a GetTokenAndSignature operation.  

## Syntax  
  
```cpp
PartyError CompleteGetTokenAndSignatureRequest(  
    uint32_t correlationId,  
    PartyBool succeeded,  
    PartyString token,  
    PartyString signature  
)  
```  
  
### Parameters  
  
**`correlationId`** &nbsp; uint32_t  
  
The correlation id of the web request for which the token and signature were requested.  
  
**`succeeded`** &nbsp; [PartyBool](../../../../reference/typedefs.md)  
  
The title succeeded the token and signature request.  
  
**`token`** &nbsp; [PartyString](../../../../reference/typedefs.md)  
*optional*  
  
The token for the request, if necessary, as a null terminated string.  
  
**`signature`** &nbsp; [PartyString](../../../../reference/typedefs.md)  
*optional*  
  
The signature for the request, if necessary, as a null terminated string.  
  
  
### Return value  
PartyError
  
```c_partyErrorSuccess``` if the call succeeded or an error code otherwise. The human-readable form of the error code can be retrieved via [GetErrorMessage()](partyxblmanager_geterrormessage.md).
  
## Remarks  
  
The title can use the Xbox Authentication Library (XAL) to fulfill these request by calling the ```XalUserGetTokenAndSignatureSilentlyAsync``` function.  
This should only be called in response to a [PartyXblTokenAndSignatureRequestedStateChange](../../../structs/partyxbltokenandsignaturerequestedstatechange.md).
  
## Requirements  
  
**Header:** PartyXboxLive.h

**Library:** PartyXboxLive.lib

**Supported platforms:** Windows PC, XBOX One family consoles, and XBOX Series X|S consoles, in the XBOX Game Development Kit (GDK). For the Party SDKs for other platforms, see [PlayFab Party SDKs](../../../../party-sdks.md).
  
## See also  
[PartyXblManager](../partyxblmanager.md)  
[PartyXblTokenAndSignatureRequestedStateChange](../../../structs/partyxbltokenandsignaturerequestedstatechange.md)
  
  
