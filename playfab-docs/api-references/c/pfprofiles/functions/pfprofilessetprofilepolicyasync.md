---
author: jasonsandlin
title: "PFProfilesSetProfilePolicyAsync"
description: "Sets the profiles access policy"
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFProfilesSetProfilePolicyAsync  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfprofiles/functions/pfprofilessetprofilepolicyasync)

Sets the profiles access policy  

## Syntax  
  
```cpp
HRESULT PFProfilesSetProfilePolicyAsync(  
    PFEntityHandle entityHandle,  
    const PFProfilesSetEntityProfilePolicyRequest* request,  
    XAsyncBlock* async  
)  
```  
  
### Parameters  
  
**`entityHandle`** &nbsp; PFEntityHandle  
  
PFEntityHandle to use for authentication.  
  
**`request`** &nbsp; [PFProfilesSetEntityProfilePolicyRequest*](../../pfprofilestypes/structs/pfprofilessetentityprofilepolicyrequest.md)  
  
Populated request object.  
  
**`async`** &nbsp; XAsyncBlock*  
*_Inout_*  
  
XAsyncBlock for the async operation.  
  
  
### Return value
Type: HRESULT
  
Result code for this API operation.
  
## Remarks  
  
This API is available on all platforms. This will set the access policy statements on the given entity profile. This is not additive, any existing statements will be replaced with the statements in this request. See also ProfileGetProfileAsync. When the asynchronous task is complete, call [PFProfilesSetProfilePolicyGetResultSize](pfprofilessetprofilepolicygetresultsize.md) and [PFProfilesSetProfilePolicyGetResult](pfprofilessetprofilepolicygetresult.md) to get the result.
  
## Requirements  
  
**Header:** PFProfiles.h
  
## See also  
[PFProfiles members](../pfprofiles_members.md)  

  
  
