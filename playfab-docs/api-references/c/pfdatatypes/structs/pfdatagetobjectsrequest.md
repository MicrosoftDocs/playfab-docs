---
author: jasonsandlin
title: "PFDataGetObjectsRequest"
description: "PFDataGetObjectsRequest data model. Gets JSON objects from an entity profile and returns it. ."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFDataGetObjectsRequest  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfdatatypes/structs/pfdatagetobjectsrequest)

PFDataGetObjectsRequest data model. Gets JSON objects from an entity profile and returns it. .  

## Syntax  
  
```cpp
typedef struct PFDataGetObjectsRequest {  
    PFStringDictionaryEntry const* customTags;  
    uint32_t customTagsCount;  
    PFEntityKey const* entity;  
    bool const* escapeObject;  
} PFDataGetObjectsRequest;  
```
  
### Members  
  
**`customTags`** &nbsp; [PFStringDictionaryEntry](../../pftypes/structs/pfstringdictionaryentry.md) const*  
*may be nullptr*  
  
(Optional) The optional custom tags associated with the request (e.g. build number, external trace identifiers, etc.).
  
**`customTagsCount`** &nbsp; uint32_t  
  
Count of customTags
  
**`entity`** &nbsp; [PFEntityKey](../../pftypes/structs/pfentitykey-c.md) const*  
  
The entity to perform this action on.
  
**`escapeObject`** &nbsp; bool const*  
*may be nullptr*  
  
(Optional) Determines whether the object will be returned as an escaped JSON string or as a un-escaped JSON object. Default is JSON object.
  
  
## Requirements  
  
**Header:** PFDataTypes.h
  
## See also  
[PFDataTypes members](../pfdatatypes_members.md)  

  
  
