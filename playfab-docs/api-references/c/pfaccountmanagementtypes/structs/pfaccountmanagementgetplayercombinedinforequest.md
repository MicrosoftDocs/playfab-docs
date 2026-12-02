---
author: jasonsandlin
title: "PFAccountManagementGetPlayerCombinedInfoRequest"
description: "PFAccountManagementGetPlayerCombinedInfoRequest data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 09/08/2026
---

# PFAccountManagementGetPlayerCombinedInfoRequest  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfaccountmanagementtypes/structs/pfaccountmanagementgetplayercombinedinforequest)

PFAccountManagementGetPlayerCombinedInfoRequest data model.  

## Syntax  
  
```cpp
typedef struct PFAccountManagementGetPlayerCombinedInfoRequest {  
    PFStringDictionaryEntry const* customTags;  
    uint32_t customTagsCount;  
    PFGetPlayerCombinedInfoRequestParams const* infoRequestParameters;  
    const char* playFabId;  
} PFAccountManagementGetPlayerCombinedInfoRequest;  
```
  
### Members  
  
**`customTags`** &nbsp; [PFStringDictionaryEntry](../../pftypes/structs/pfstringdictionaryentry.md) const*  
*may be nullptr*  
  
(Optional) The optional custom tags associated with the request (e.g. build number, external trace identifiers, etc.).
  
**`customTagsCount`** &nbsp; uint32_t  
  
Count of customTags
  
**`infoRequestParameters`** &nbsp; [PFGetPlayerCombinedInfoRequestParams](../../pftypes/structs/pfgetplayercombinedinforequestparams.md) const*  
  
Flags for which pieces of info to return for the user.
  
**`playFabId`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) PlayFabId of the user whose data will be returned. If not filled included, we return the data for the calling player. .
  
  
## Requirements  
  
**Header:** PFAccountManagementTypes.h
  
## See also  
[PFAccountManagementTypes members](../pfaccountmanagementtypes_members.md)  

  
  
