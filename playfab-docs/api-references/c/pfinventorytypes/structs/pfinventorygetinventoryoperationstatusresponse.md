---
author: jasonsandlin
title: "PFInventoryGetInventoryOperationStatusResponse"
description: "PFInventoryGetInventoryOperationStatusResponse data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFInventoryGetInventoryOperationStatusResponse  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfinventorytypes/structs/pfinventorygetinventoryoperationstatusresponse)

PFInventoryGetInventoryOperationStatusResponse data model.  

## Syntax  
  
```cpp
typedef struct PFInventoryGetInventoryOperationStatusResponse {  
    const char* operationStatus;  
} PFInventoryGetInventoryOperationStatusResponse;  
```
  
### Members  
  
**`operationStatus`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The inventory operation status.
  
  
## Requirements  
  
**Header:** PFInventoryTypes.h
  
## See also  
[PFInventoryTypes members](../pfinventorytypes_members.md)  

  
  
