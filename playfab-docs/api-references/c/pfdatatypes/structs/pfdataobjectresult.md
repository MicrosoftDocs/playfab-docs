---
author: jasonsandlin
title: "PFDataObjectResult"
description: "PFDataObjectResult data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFDataObjectResult  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfdatatypes/structs/pfdataobjectresult)

PFDataObjectResult data model.  

## Syntax  
  
```cpp
typedef struct PFDataObjectResult {  
    PFJsonObject dataObject;  
    const char* escapedDataObject;  
    const char* objectName;  
} PFDataObjectResult;  
```
  
### Members  
  
**`dataObject`** &nbsp; [PFJsonObject](../../pftypes/structs/pfjsonobject.md)  
  
(Optional) Un-escaped JSON object, if EscapeObject false or default.
  
**`escapedDataObject`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) Escaped string JSON body of the object, if EscapeObject is true.
  
**`objectName`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) Name of the object. Restricted to a-Z, 0-9, '(', ')', '_', '-' and '.'.
  
  
## Requirements  
  
**Header:** PFDataTypes.h
  
## See also  
[PFDataTypes members](../pfdatatypes_members.md)  

  
  
