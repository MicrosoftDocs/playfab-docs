---
author: jasonsandlin
title: "PFDataGetObjectsResponse"
description: "PFDataGetObjectsResponse data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFDataGetObjectsResponse  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfdatatypes/structs/pfdatagetobjectsresponse)

PFDataGetObjectsResponse data model.  

## Syntax  
  
```cpp
typedef struct PFDataGetObjectsResponse {  
    PFEntityKey const* entity;  
    PFDataObjectResultDictionaryEntry const* objects;  
    uint32_t objectsCount;  
    int32_t profileVersion;  
} PFDataGetObjectsResponse;  
```
  
### Members  
  
**`entity`** &nbsp; [PFEntityKey](../../pftypes/structs/pfentitykey-c.md) const*  
*may be nullptr*  
  
(Optional) The entity id and type.
  
**`objects`** &nbsp; PFDataObjectResultDictionaryEntry const*  
*may be nullptr*  
  
(Optional) Requested objects that the calling entity has access to.
  
**`objectsCount`** &nbsp; uint32_t  
  
Count of objects
  
**`profileVersion`** &nbsp; int32_t  
  
The current version of the profile, can be used for concurrency control during updates.
  
  
## Requirements  
  
**Header:** PFDataTypes.h
  
## See also  
[PFDataTypes members](../pfdatatypes_members.md)  

  
  
