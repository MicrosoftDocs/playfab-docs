---
author: jasonsandlin
title: "PFProfilesGetTitlePlayersFromMasterPlayerAccountIdsAsync"
description: "Retrieves the title player accounts associated with the given master player account."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFProfilesGetTitlePlayersFromMasterPlayerAccountIdsAsync  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfprofiles/functions/pfprofilesgettitleplayersfrommasterplayeraccountidsasync)

Retrieves the title player accounts associated with the given master player account.  

## Syntax  
  
```cpp
HRESULT PFProfilesGetTitlePlayersFromMasterPlayerAccountIdsAsync(  
    PFEntityHandle entityHandle,  
    const PFProfilesGetTitlePlayersFromMasterPlayerAccountIdsRequest* request,  
    XAsyncBlock* async  
)  
```  
  
### Parameters  
  
**`entityHandle`** &nbsp; PFEntityHandle  
  
PFEntityHandle to use for authentication.  
  
**`request`** &nbsp; [PFProfilesGetTitlePlayersFromMasterPlayerAccountIdsRequest*](../../pfprofilestypes/structs/pfprofilesgettitleplayersfrommasterplayeraccountidsrequest.md)  
  
Populated request object.  
  
**`async`** &nbsp; XAsyncBlock*  
*_Inout_*  
  
XAsyncBlock for the async operation.  
  
  
### Return value
Type: HRESULT
  
Result code for this API operation.
  
## Remarks  
  
This API is available on all platforms. Given a master player account id (PlayFab ID), returns all title player accounts associated with it. When the asynchronous task is complete, call [PFProfilesGetTitlePlayersFromMasterPlayerAccountIdsGetResultSize](pfprofilesgettitleplayersfrommasterplayeraccountidsgetresultsize.md) and [PFProfilesGetTitlePlayersFromMasterPlayerAccountIdsGetResult](pfprofilesgettitleplayersfrommasterplayeraccountidsgetresult.md) to get the result.
  
## Requirements  
  
**Header:** PFProfiles.h
  
## See also  
[PFProfiles members](../pfprofiles_members.md)  

  
  
