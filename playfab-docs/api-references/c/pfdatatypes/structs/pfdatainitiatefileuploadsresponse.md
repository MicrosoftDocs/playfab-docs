---
author: jasonsandlin
title: "PFDataInitiateFileUploadsResponse"
description: "PFDataInitiateFileUploadsResponse data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFDataInitiateFileUploadsResponse  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfdatatypes/structs/pfdatainitiatefileuploadsresponse)

PFDataInitiateFileUploadsResponse data model.  

## Syntax  
  
```cpp
typedef struct PFDataInitiateFileUploadsResponse {  
    PFEntityKey const* entity;  
    int32_t profileVersion;  
    PFDataInitiateFileUploadMetadata const* uploadDetails;  
    uint32_t uploadDetailsCount;  
} PFDataInitiateFileUploadsResponse;  
```
  
### Members  
  
**`entity`** &nbsp; [PFEntityKey](../../pftypes/structs/pfentitykey-c.md) const*  
*may be nullptr*  
  
(Optional) The entity id and type.
  
**`profileVersion`** &nbsp; int32_t  
  
The current version of the profile, can be used for concurrency control during updates.
  
**`uploadDetails`** &nbsp; [PFDataInitiateFileUploadMetadata](pfdatainitiatefileuploadmetadata.md) const*  
*may be nullptr*  
  
(Optional) Collection of file names and upload urls.
  
**`uploadDetailsCount`** &nbsp; uint32_t  
  
Count of uploadDetails
  
  
## Requirements  
  
**Header:** PFDataTypes.h
  
## See also  
[PFDataTypes members](../pfdatatypes_members.md)  

  
  
