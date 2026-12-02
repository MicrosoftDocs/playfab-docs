---
author: jasonsandlin
title: "PFEventPipelineBatchUploadSucceededEventHandler"
description: "A handler invoked when the SDK successfully uploads a batch of events."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFEventPipelineBatchUploadSucceededEventHandler  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfeventpipeline/functions/pfeventpipelinebatchuploadsucceededeventhandler)

A handler invoked when the SDK successfully uploads a batch of events.  

## Syntax  
  
```cpp
void PFEventPipelineBatchUploadSucceededEventHandler(  
    void* context,  
    PFUploadedEvent eventPipelineUploadedEvents,  
    size_t eventPipelineUploadedEventsCount  
)  
```  
  
### Parameters  
  
**`context`** &nbsp; void*  
*optional*  
  
Optional context pointer to data used by the event handler.  
  
**`eventPipelineUploadedEvents`** &nbsp; [PFUploadedEvent](../structs/pfuploadedevent.md)  
  
The array of PFEventPipelineUploadedEvents that was uploaded.  
  
**`eventPipelineUploadedEventsCount`** &nbsp; size_t  
  
The number of entries in the eventPipelineUploadedEvents array.  
  
  
### Return value
Type: void
  
TBD  
  
## Remarks  
  
Arguments besides context are owned by the SDK and only guaranteed to be valid within the callback.
  
## Requirements  
  
**Header:** PFEventPipeline.h
  
## See also  
[PFEventPipeline members](../pfeventpipeline_members.md)  

  
  
