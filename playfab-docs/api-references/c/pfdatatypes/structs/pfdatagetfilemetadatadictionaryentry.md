---
author: jasonsandlin
title: "PFDataGetFileMetadataDictionaryEntry"
description: "Dictionary entry for an associative array with PFDataGetFileMetadata values."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFDataGetFileMetadataDictionaryEntry  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfdatatypes/structs/pfdatagetfilemetadatadictionaryentry)

Dictionary entry for an associative array with PFDataGetFileMetadata values.  

## Syntax  
  
```cpp
typedef struct PFDataGetFileMetadataDictionaryEntry {  
    const char* key;  
    PFDataGetFileMetadata const* value;  
} PFDataGetFileMetadataDictionaryEntry;  
```
  
### Members  
  
**`key`** &nbsp; const char*  
*is null-terminated*  
  
TBD  
  
**`value`** &nbsp; [PFDataGetFileMetadata](pfdatagetfilemetadata.md) const*  
  
TBD  
  
  
## Requirements  
  
**Header:** PFDataTypes.h
  
## See also  
[PFDataTypes members](../pfdatatypes_members.md)  

  
  
