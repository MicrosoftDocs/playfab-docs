---
author: jasonsandlin
title: "PFProfilesEntityDataObject"
description: "PFProfilesEntityDataObject data model. An entity object and its associated meta data."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFProfilesEntityDataObject  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfprofilestypes/structs/pfprofilesentitydataobject)

PFProfilesEntityDataObject data model. An entity object and its associated meta data.  

## Syntax  
  
```cpp
typedef struct PFProfilesEntityDataObject {  
    PFJsonObject dataObject;  
    const char* escapedDataObject;  
    const char* objectName;  
} PFProfilesEntityDataObject;  
```
  
### Members  
  
**`dataObject`** &nbsp; [PFJsonObject](../../pftypes/structs/pfjsonobject.md)  
  
(Optional) Un-escaped JSON object, if DataAsObject is true.
  
**`escapedDataObject`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) Escaped string JSON body of the object, if DataAsObject is default or false.
  
**`objectName`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) Name of this object.
  
  
## Requirements  
  
**Header:** PFProfilesTypes.h
  
## See also  
[PFProfilesTypes members](../pfprofilestypes_members.md)  

  
  
