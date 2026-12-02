---
author: jasonsandlin
title: "PFPlayerDataManagementClientGetPlayerCustomPropertyRequest"
description: "PFPlayerDataManagementClientGetPlayerCustomPropertyRequest data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 09/08/2026
---

# PFPlayerDataManagementClientGetPlayerCustomPropertyRequest  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfplayerdatamanagementtypes/structs/pfplayerdatamanagementclientgetplayercustompropertyrequest)

PFPlayerDataManagementClientGetPlayerCustomPropertyRequest data model.  

## Syntax  
  
```cpp
typedef struct PFPlayerDataManagementClientGetPlayerCustomPropertyRequest {  
    const char* propertyName;  
} PFPlayerDataManagementClientGetPlayerCustomPropertyRequest;  
```
  
### Members  
  
**`propertyName`** &nbsp; const char*  
*is null-terminated*  
  
Specific property name to search for in the player's properties.
  
  
## Requirements  
  
**Header:** PFPlayerDataManagementTypes.h
  
## See also  
[PFPlayerDataManagementTypes members](../pfplayerdatamanagementtypes_members.md)  

  
  
