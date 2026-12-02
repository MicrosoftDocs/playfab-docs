---
author: jasonsandlin
title: "PFCatalogDisplayPropertyIndexInfo"
description: "PFCatalogDisplayPropertyIndexInfo data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFCatalogDisplayPropertyIndexInfo  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfcatalogtypes/structs/pfcatalogdisplaypropertyindexinfo)

PFCatalogDisplayPropertyIndexInfo data model.  

## Syntax  
  
```cpp
typedef struct PFCatalogDisplayPropertyIndexInfo {  
    const char* name;  
    PFCatalogDisplayPropertyType const* type;  
} PFCatalogDisplayPropertyIndexInfo;  
```
  
### Members  
  
**`name`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The property name in the 'DisplayProperties' property to be indexed.
  
**`type`** &nbsp; [PFCatalogDisplayPropertyType](../enums/pfcatalogdisplaypropertytype.md) const*  
*may be nullptr*  
  
(Optional) The type of the property to be indexed.
  
  
## Requirements  
  
**Header:** PFCatalogTypes.h
  
## See also  
[PFCatalogTypes members](../pfcatalogtypes_members.md)  

  
  
