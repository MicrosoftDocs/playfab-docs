---
author: jasonsandlin
title: "PFEventPipelineUpdateConfiguration"
description: "Update an existing pipeline configuration."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFEventPipelineUpdateConfiguration  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfeventpipeline/functions/pfeventpipelineupdateconfiguration)

Update an existing pipeline configuration.  

## Syntax  
  
```cpp
HRESULT PFEventPipelineUpdateConfiguration(  
    PFEventPipelineHandle eventPipelineHandle,  
    PFEventPipelineConfig eventPipelineConfig  
)  
```  
  
### Parameters  
  
**`eventPipelineHandle`** &nbsp; PFEventPipelineHandle  
  
The existing EventPipeline handle to add the uploading entity.  
  
**`eventPipelineConfig`** &nbsp; [PFEventPipelineConfig](../structs/pfeventpipelineconfig.md)  
  
Struct that contains the new configuration of the event pipeline.  
  
  
### Return value
Type: HRESULT
  
Result code for this API operation. Possible values are S_OK, E_PF_NOT_INITIALIZED, or E_FAIL.
  
  
## Requirements  
  
**Header:** PFEventPipeline.h
  
## See also  
[PFEventPipeline members](../pfeventpipeline_members.md)  

  
  
