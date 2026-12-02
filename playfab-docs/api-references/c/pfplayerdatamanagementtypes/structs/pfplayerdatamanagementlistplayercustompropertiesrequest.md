---
author: jasonsandlin
title: "PFPlayerDataManagementListPlayerCustomPropertiesRequest"
description: "PFPlayerDataManagementListPlayerCustomPropertiesRequest data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 09/08/2026
---

# PFPlayerDataManagementListPlayerCustomPropertiesRequest  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfplayerdatamanagementtypes/structs/pfplayerdatamanagementlistplayercustompropertiesrequest)

PFPlayerDataManagementListPlayerCustomPropertiesRequest data model.  

## Syntax  
  
```cpp
typedef struct PFPlayerDataManagementListPlayerCustomPropertiesRequest {  
    const char* playFabId;  
} PFPlayerDataManagementListPlayerCustomPropertiesRequest;  
```
  
### Members  
  
**`playFabId`** &nbsp; const char*  
*is null-terminated*  
  
Unique PlayFab assigned ID of the user on whom the operation will be performed.
  
  
## Requirements  
  
**Header:** PFPlayerDataManagementTypes.h
  
## See also  
[PFPlayerDataManagementTypes members](../pfplayerdatamanagementtypes_members.md)  

  
  
