---
author: jasonsandlin
title: "PFEventsDataConnectionAzureDataExplorerSettings"
description: "PFEventsDataConnectionAzureDataExplorerSettings data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 09/08/2026
---

# PFEventsDataConnectionAzureDataExplorerSettings  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfeventstypes/structs/pfeventsdataconnectionazuredataexplorersettings)

PFEventsDataConnectionAzureDataExplorerSettings data model.  

## Syntax  
  
```cpp
typedef struct PFEventsDataConnectionAzureDataExplorerSettings {  
    const char* clusterUri;  
    const char* database;  
    const char* table;  
} PFEventsDataConnectionAzureDataExplorerSettings;  
```
  
### Members  
  
**`clusterUri`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The URI of the ADX cluster.
  
**`database`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The database to write to.
  
**`table`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The table to write to.
  
  
## Requirements  
  
**Header:** PFEventsTypes.h
  
## See also  
[PFEventsTypes members](../pfeventstypes_members.md)  

  
  
