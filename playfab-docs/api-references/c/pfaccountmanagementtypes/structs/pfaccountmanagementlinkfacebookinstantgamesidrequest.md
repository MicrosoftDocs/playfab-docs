---
author: jasonsandlin
title: "PFAccountManagementLinkFacebookInstantGamesIdRequest"
description: "PFAccountManagementLinkFacebookInstantGamesIdRequest data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFAccountManagementLinkFacebookInstantGamesIdRequest  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfaccountmanagementtypes/structs/pfaccountmanagementlinkfacebookinstantgamesidrequest)

PFAccountManagementLinkFacebookInstantGamesIdRequest data model.  

## Syntax  
  
```cpp
typedef struct PFAccountManagementLinkFacebookInstantGamesIdRequest {  
    PFStringDictionaryEntry const* customTags;  
    uint32_t customTagsCount;  
    const char* facebookInstantGamesSignature;  
    bool const* forceLink;  
} PFAccountManagementLinkFacebookInstantGamesIdRequest;  
```
  
### Members  
  
**`customTags`** &nbsp; [PFStringDictionaryEntry](../../pftypes/structs/pfstringdictionaryentry.md) const*  
*may be nullptr*  
  
(Optional) The optional custom tags associated with the request (e.g. build number, external trace identifiers, etc.).
  
**`customTagsCount`** &nbsp; uint32_t  
  
Count of customTags
  
**`facebookInstantGamesSignature`** &nbsp; const char*  
*is null-terminated*  
  
Facebook Instant Games signature for the user.
  
**`forceLink`** &nbsp; bool const*  
*may be nullptr*  
  
(Optional) If another user is already linked to the Facebook Instant Games ID, unlink the other user and re-link.
  
  
## Requirements  
  
**Header:** PFAccountManagementTypes.h
  
## See also  
[PFAccountManagementTypes members](../pfaccountmanagementtypes_members.md)  

  
  
