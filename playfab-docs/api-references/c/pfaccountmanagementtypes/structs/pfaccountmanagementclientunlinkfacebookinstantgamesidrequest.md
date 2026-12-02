---
author: jasonsandlin
title: "PFAccountManagementClientUnlinkFacebookInstantGamesIdRequest"
description: "PFAccountManagementClientUnlinkFacebookInstantGamesIdRequest data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 09/08/2026
---

# PFAccountManagementClientUnlinkFacebookInstantGamesIdRequest  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfaccountmanagementtypes/structs/pfaccountmanagementclientunlinkfacebookinstantgamesidrequest)

PFAccountManagementClientUnlinkFacebookInstantGamesIdRequest data model.  

## Syntax  
  
```cpp
typedef struct PFAccountManagementClientUnlinkFacebookInstantGamesIdRequest {  
    PFStringDictionaryEntry const* customTags;  
    uint32_t customTagsCount;  
    const char* facebookInstantGamesId;  
} PFAccountManagementClientUnlinkFacebookInstantGamesIdRequest;  
```
  
### Members  
  
**`customTags`** &nbsp; [PFStringDictionaryEntry](../../pftypes/structs/pfstringdictionaryentry.md) const*  
*may be nullptr*  
  
(Optional) The optional custom tags associated with the request (e.g. build number, external trace identifiers, etc.).
  
**`customTagsCount`** &nbsp; uint32_t  
  
Count of customTags
  
**`facebookInstantGamesId`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) Facebook Instant Games identifier for the user. If not specified, the most recently signed in ID will be used.
  
  
## Requirements  
  
**Header:** PFAccountManagementTypes.h
  
## See also  
[PFAccountManagementTypes members](../pfaccountmanagementtypes_members.md)  

  
  
