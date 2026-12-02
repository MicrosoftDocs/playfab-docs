---
author: jasonsandlin
title: "PFDataInitiateFileUploadMetadata"
description: "PFDataInitiateFileUploadMetadata data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFDataInitiateFileUploadMetadata  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfdatatypes/structs/pfdatainitiatefileuploadmetadata)

PFDataInitiateFileUploadMetadata data model.  

## Syntax  
  
```cpp
typedef struct PFDataInitiateFileUploadMetadata {  
    const char* fileName;  
    const char* uploadUrl;  
} PFDataInitiateFileUploadMetadata;  
```
  
### Members  
  
**`fileName`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) Name of the file.
  
**`uploadUrl`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) Location the data should be sent to via an HTTP PUT operation.
  
  
## Requirements  
  
**Header:** PFDataTypes.h
  
## See also  
[PFDataTypes members](../pfdatatypes_members.md)  

  
  
