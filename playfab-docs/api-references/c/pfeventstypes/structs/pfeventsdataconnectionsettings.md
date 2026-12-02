---
author: jasonsandlin
title: "PFEventsDataConnectionSettings"
description: "PFEventsDataConnectionSettings data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 09/08/2026
---

# PFEventsDataConnectionSettings  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfeventstypes/structs/pfeventsdataconnectionsettings)

PFEventsDataConnectionSettings data model.  

## Syntax  
  
```cpp
typedef struct PFEventsDataConnectionSettings {  
    PFEventsDataConnectionAzureBlobSettings const* azureBlobSettings;  
    PFEventsDataConnectionAzureDataExplorerSettings const* azureDataExplorerSettings;  
    PFEventsDataConnectionFabricKQLSettings const* azureFabricKQLSettings;  
} PFEventsDataConnectionSettings;  
```
  
### Members  
  
**`azureBlobSettings`** &nbsp; [PFEventsDataConnectionAzureBlobSettings](pfeventsdataconnectionazureblobsettings.md) const*  
*may be nullptr*  
  
(Optional) Settings if the type of connection is AzureBlobStorage.
  
**`azureDataExplorerSettings`** &nbsp; [PFEventsDataConnectionAzureDataExplorerSettings](pfeventsdataconnectionazuredataexplorersettings.md) const*  
*may be nullptr*  
  
(Optional) Settings if the type of connection is AzureDataExplorer.
  
**`azureFabricKQLSettings`** &nbsp; [PFEventsDataConnectionFabricKQLSettings](pfeventsdataconnectionfabrickqlsettings.md) const*  
*may be nullptr*  
  
(Optional) Settings if the type of connection is FabricKQL.
  
  
## Requirements  
  
**Header:** PFEventsTypes.h
  
## See also  
[PFEventsTypes members](../pfeventstypes_members.md)  

  
  
