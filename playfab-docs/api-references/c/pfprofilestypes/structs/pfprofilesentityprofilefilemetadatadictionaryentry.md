---
author: jasonsandlin
title: "PFProfilesEntityProfileFileMetadataDictionaryEntry"
description: "Dictionary entry for an associative array with PFProfilesEntityProfileFileMetadata values."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFProfilesEntityProfileFileMetadataDictionaryEntry  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfprofilestypes/structs/pfprofilesentityprofilefilemetadatadictionaryentry)

Dictionary entry for an associative array with PFProfilesEntityProfileFileMetadata values.  

## Syntax  
  
```cpp
typedef struct PFProfilesEntityProfileFileMetadataDictionaryEntry {  
    const char* key;  
    PFProfilesEntityProfileFileMetadata const* value;  
} PFProfilesEntityProfileFileMetadataDictionaryEntry;  
```
  
### Members  
  
**`key`** &nbsp; const char*  
*is null-terminated*  
  
TBD  
  
**`value`** &nbsp; [PFProfilesEntityProfileFileMetadata](pfprofilesentityprofilefilemetadata.md) const*  
  
TBD  
  
  
## Requirements  
  
**Header:** PFProfilesTypes.h
  
## See also  
[PFProfilesTypes members](../pfprofilestypes_members.md)  

  
  
