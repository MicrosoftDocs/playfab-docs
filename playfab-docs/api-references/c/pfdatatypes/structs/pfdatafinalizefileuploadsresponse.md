---
author: jasonsandlin
title: "PFDataFinalizeFileUploadsResponse"
description: "PFDataFinalizeFileUploadsResponse data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFDataFinalizeFileUploadsResponse  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfdatatypes/structs/pfdatafinalizefileuploadsresponse)

PFDataFinalizeFileUploadsResponse data model.  

## Syntax  
  
```cpp
typedef struct PFDataFinalizeFileUploadsResponse {  
    PFEntityKey const* entity;  
    PFDataGetFileMetadataDictionaryEntry const* metadata;  
    uint32_t metadataCount;  
    int32_t profileVersion;  
} PFDataFinalizeFileUploadsResponse;  
```
  
### Members  
  
**`entity`** &nbsp; [PFEntityKey](../../pftypes/structs/pfentitykey-c.md) const*  
*may be nullptr*  
  
(Optional) The entity id and type.
  
**`metadata`** &nbsp; PFDataGetFileMetadataDictionaryEntry const*  
*may be nullptr*  
  
(Optional) Collection of metadata for the entity's files.
  
**`metadataCount`** &nbsp; uint32_t  
  
Count of metadata
  
**`profileVersion`** &nbsp; int32_t  
  
The current version of the profile, can be used for concurrency control during updates.
  
  
## Requirements  
  
**Header:** PFDataTypes.h
  
## See also  
[PFDataTypes members](../pfdatatypes_members.md)  

  
  
