---
author: jasonsandlin
title: "PFSegmentsServerRemovePlayerTagAsync"
description: "Remove a given tag from a player profile. The tag's namespace is automatically generated based on the source of the tag."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: "11/13/2026"
---

# PFSegmentsServerRemovePlayerTagAsync  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfsegments/functions/pfsegmentsserverremoveplayertagasync)

Remove a given tag from a player profile. The tag's namespace is automatically generated based on the source of the tag.  

## Syntax  
  
```cpp
HRESULT PFSegmentsServerRemovePlayerTagAsync(  
    PFEntityHandle titleEntityHandle,  
    const PFSegmentsRemovePlayerTagRequest* request,  
    XAsyncBlock* async  
)  
```  
  
### Parameters  
  
**`titleEntityHandle`** &nbsp; PFEntityHandle  
  
PFEntityHandle for a title Entity obtained using PFAuthenticationGetEntityWithSecretKeyAsync.  
  
**`request`** &nbsp; [PFSegmentsRemovePlayerTagRequest*](../../pfsegmentstypes/structs/pfsegmentsremoveplayertagrequest.md)  
  
Populated request object.  
  
**`async`** &nbsp; XAsyncBlock*  
*_Inout_*  
  
XAsyncBlock for the async operation.  
  
  
### Return value
Type: HRESULT
  
Result code for this API operation.
  
## Remarks  
  
This API is available on Windows, Linux, and macOS. This API will trigger a player_tag_removed event and remove a tag with the given TagName and PlayFabID from the corresponding player profile. TagName can be used for segmentation and it is limited to 256 characters. See also [PFSegmentsServerAddPlayerTagAsync](pfsegmentsserveraddplayertagasync.md) and [PFSegmentsServerGetPlayerTagsAsync](pfsegmentsservergetplayertagsasync.md). Call XAsyncGetStatus to get the status of the operation. If the service call is unsuccessful, the async result will be one of global PlayFab Service errors. See doc page "Handling PlayFab Errors" for more details on error handling.
  
## Requirements  
  
**Header:** PFSegments.h
  
## See also  
[PFSegments members](../pfsegments_members.md)  

  
  
