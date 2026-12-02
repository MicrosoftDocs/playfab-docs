---
author: jasonsandlin
title: "PFProfilesSetProfileLanguageAsync"
description: "Updates the entity's language. The precedence hierarchy for communication to the player is Title Player Account language, Master Player Account language, and then title default language if the first two aren't set or supported."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFProfilesSetProfileLanguageAsync  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfprofiles/functions/pfprofilessetprofilelanguageasync)

Updates the entity's language. The precedence hierarchy for communication to the player is Title Player Account language, Master Player Account language, and then title default language if the first two aren't set or supported.  

## Syntax  
  
```cpp
HRESULT PFProfilesSetProfileLanguageAsync(  
    PFEntityHandle entityHandle,  
    const PFProfilesSetProfileLanguageRequest* request,  
    XAsyncBlock* async  
)  
```  
  
### Parameters  
  
**`entityHandle`** &nbsp; PFEntityHandle  
  
PFEntityHandle to use for authentication.  
  
**`request`** &nbsp; [PFProfilesSetProfileLanguageRequest*](../../pfprofilestypes/structs/pfprofilessetprofilelanguagerequest.md)  
  
Populated request object.  
  
**`async`** &nbsp; XAsyncBlock*  
*_Inout_*  
  
XAsyncBlock for the async operation.  
  
  
### Return value
Type: HRESULT
  
Result code for this API operation.
  
## Remarks  
  
This API is available on all platforms. Given an entity profile, will update its language to the one passed in if the profile's version is equal to the one passed in. When the asynchronous task is complete, call [PFProfilesSetProfileLanguageGetResultSize](pfprofilessetprofilelanguagegetresultsize.md) and [PFProfilesSetProfileLanguageGetResult](pfprofilessetprofilelanguagegetresult.md) to get the result.
  
## Requirements  
  
**Header:** PFProfiles.h
  
## See also  
[PFProfiles members](../pfprofiles_members.md)  

  
  
