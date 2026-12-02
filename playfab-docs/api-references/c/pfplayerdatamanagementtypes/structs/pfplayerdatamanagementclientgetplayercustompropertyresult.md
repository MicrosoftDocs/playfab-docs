---
author: jasonsandlin
title: "PFPlayerDataManagementClientGetPlayerCustomPropertyResult"
description: "PFPlayerDataManagementClientGetPlayerCustomPropertyResult data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 09/08/2026
---

# PFPlayerDataManagementClientGetPlayerCustomPropertyResult  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfplayerdatamanagementtypes/structs/pfplayerdatamanagementclientgetplayercustompropertyresult)

PFPlayerDataManagementClientGetPlayerCustomPropertyResult data model.  

## Syntax  
  
```cpp
typedef struct PFPlayerDataManagementClientGetPlayerCustomPropertyResult {  
    int32_t propertiesVersion;  
    PFPlayerDataManagementCustomPropertyDetails const* property;  
} PFPlayerDataManagementClientGetPlayerCustomPropertyResult;  
```
  
### Members  
  
**`propertiesVersion`** &nbsp; int32_t  
  
Indicates the current version of a player's properties that have been set. This is incremented after updates and deletes. This version can be provided in update and delete calls for concurrency control.
  
**`property`** &nbsp; [PFPlayerDataManagementCustomPropertyDetails](pfplayerdatamanagementcustompropertydetails.md) const*  
*may be nullptr*  
  
(Optional) Player specific property and its corresponding value.
  
  
## Requirements  
  
**Header:** PFPlayerDataManagementTypes.h
  
## See also  
[PFPlayerDataManagementTypes members](../pfplayerdatamanagementtypes_members.md)  

  
  
