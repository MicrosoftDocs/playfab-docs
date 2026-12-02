---
author: jasonsandlin
title: "PFEventPipelineCreateTelemetryPipelineHandleWithKey"
description: "Creates an event pipeline to upload Telemetry events using a Telemetry Key."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFEventPipelineCreateTelemetryPipelineHandleWithKey  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfeventpipeline/functions/pfeventpipelinecreatetelemetrypipelinehandlewithkey)

Creates an event pipeline to upload Telemetry events using a Telemetry Key.  

## Syntax  
  
```cpp
HRESULT PFEventPipelineCreateTelemetryPipelineHandleWithKey(  
    PFEventPipelineTelemetryKeyConfig* eventPipelineTelemetryKeyConfig,  
    XTaskQueueHandle queue,  
    PFEventPipelineBatchUploadSucceededEventHandler* eventPipelineBatchUploadedEventHandler,  
    PFEventPipelineBatchUploadFailedEventHandler* eventPipelineBatchFailedEventHandler,  
    void* handlerContext,  
    PFEventPipelineHandle* eventPipelineHandle  
)  
```  
  
### Parameters  
  
**`eventPipelineTelemetryKeyConfig`** &nbsp; [PFEventPipelineTelemetryKeyConfig*](../structs/pfeventpipelinetelemetrykeyconfig.md)  
  
The Configuration to use if telemetry key logging will be used.  
  
**`queue`** &nbsp; XTaskQueueHandle  
*optional*  
  
The async queue where background work will be scheduled and where event callbacks will be invoked.  
  
**`eventPipelineBatchUploadedEventHandler`** &nbsp; PFEventPipelineBatchUploadSucceededEventHandler*  
*optional*  
  
Optional handler that will be invoked when a batch of events is uploaded.  
  
**`eventPipelineBatchFailedEventHandler`** &nbsp; PFEventPipelineBatchUploadFailedEventHandler*  
*optional*  
  
Optional handler that will be invoked when uploading a batch of events fails.  
  
**`handlerContext`** &nbsp; void*  
*optional*  
  
Optional pointer to data used by the event handlers.  
  
**`eventPipelineHandle`** &nbsp; PFEventPipelineHandle*  
*output*  
  
Handle to the created pipeline. Needs to be closed with PFEventPipelineCloseHandle when it isn't needed.  
  
  
### Return value
Type: HRESULT
  
Result code for this API operation. Possible values are S_OK, E_INVALIDARG, E_PF_NOT_INITIALIZED or E_FAIL.
  
  
## Requirements  
  
**Header:** PFEventPipeline.h
  
## See also  
[PFEventPipeline members](../pfeventpipeline_members.md)  

  
  
