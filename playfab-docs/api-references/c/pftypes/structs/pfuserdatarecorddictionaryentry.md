---
author: jasonsandlin
title: "PFUserDataRecordDictionaryEntry"
description: "Dictionary entry for an associative array with PFUserDataRecord values."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: "11/13/2026"
---

# PFUserDataRecordDictionaryEntry  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pftypes/structs/pfuserdatarecorddictionaryentry)

Dictionary entry for an associative array with PFUserDataRecord values.  

## Syntax  
  
```cpp
typedef struct PFUserDataRecordDictionaryEntry {  
    const char* key;  
    PFUserDataRecord const* value;  
} PFUserDataRecordDictionaryEntry;  
```
  
### Members  
  
**`key`** &nbsp; const char*  
*is null-terminated*  
  
The key of the entry.  
  
**`value`** &nbsp; [PFUserDataRecord](pfuserdatarecord.md) const*  
  
The `PFUserDataRecord` value associated with `key`.  
  
  
## Requirements  
  
**Header:** PFTypes.h
  
## See also  
[PFTypes members](../pftypes_members.md)  

  
  
