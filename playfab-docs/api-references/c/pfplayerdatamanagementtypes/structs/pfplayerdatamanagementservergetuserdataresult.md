---
author: jasonsandlin
title: "PFPlayerDataManagementServerGetUserDataResult"
description: "PFPlayerDataManagementServerGetUserDataResult data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFPlayerDataManagementServerGetUserDataResult  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfplayerdatamanagementtypes/structs/pfplayerdatamanagementservergetuserdataresult)

PFPlayerDataManagementServerGetUserDataResult data model.  

## Syntax  
  
```cpp
typedef struct PFPlayerDataManagementServerGetUserDataResult {  
    PFUserDataRecordDictionaryEntry const* data;  
    uint32_t dataCount;  
    uint32_t dataVersion;  
    const char* playFabId;  
} PFPlayerDataManagementServerGetUserDataResult;  
```
  
### Members  
  
**`data`** &nbsp; [PFUserDataRecordDictionaryEntry](../../pftypes/structs/pfuserdatarecorddictionaryentry.md) const*  
*may be nullptr*  
  
(Optional) User specific data for this title.
  
**`dataCount`** &nbsp; uint32_t  
  
Count of data
  
**`dataVersion`** &nbsp; uint32_t  
  
Indicates the current version of the data that has been set. This is incremented with every set call for that type of data (read-only, internal, etc). This version can be provided in Get calls to find updated data.
  
**`playFabId`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) PlayFab unique identifier of the user whose custom data is being returned.
  
  
## Requirements  
  
**Header:** PFPlayerDataManagementTypes.h
  
## See also  
[PFPlayerDataManagementTypes members](../pfplayerdatamanagementtypes_members.md)  

  
  
