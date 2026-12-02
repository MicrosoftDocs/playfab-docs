---
author: jasonsandlin
title: "PFCatalogSetItemModerationStateRequest"
description: "PFCatalogSetItemModerationStateRequest data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 09/08/2026
---

# PFCatalogSetItemModerationStateRequest  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfcatalogtypes/structs/pfcatalogsetitemmoderationstaterequest)

PFCatalogSetItemModerationStateRequest data model.  

## Syntax  
  
```cpp
typedef struct PFCatalogSetItemModerationStateRequest {  
    PFCatalogCatalogAlternateId const* alternateId;  
    PFStringDictionaryEntry const* customTags;  
    uint32_t customTagsCount;  
    const char* id;  
    const char* reason;  
    PFCatalogModerationStatus const* status;  
} PFCatalogSetItemModerationStateRequest;  
```
  
### Members  
  
**`alternateId`** &nbsp; [PFCatalogCatalogAlternateId](pfcatalogcatalogalternateid.md) const*  
*may be nullptr*  
  
(Optional) An alternate ID associated with this item.
  
**`customTags`** &nbsp; [PFStringDictionaryEntry](../../pftypes/structs/pfstringdictionaryentry.md) const*  
*may be nullptr*  
  
(Optional) The optional custom tags associated with the request (e.g. build number, external trace identifiers, etc.).
  
**`customTagsCount`** &nbsp; uint32_t  
  
Count of customTags
  
**`id`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The unique ID of the item.
  
**`reason`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The reason for the moderation state change for the associated item.
  
**`status`** &nbsp; [PFCatalogModerationStatus](../enums/pfcatalogmoderationstatus.md) const*  
*may be nullptr*  
  
(Optional) The status to set for the associated item.
  
  
## Requirements  
  
**Header:** PFCatalogTypes.h
  
## See also  
[PFCatalogTypes members](../pfcatalogtypes_members.md)  

  
  
