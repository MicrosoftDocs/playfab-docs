---
author: jasonsandlin
title: "PFEventPipelineDuplicateHandle"
description: "Duplicates a PFEventPipelineHandle."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 09/08/2026
---

# PFEventPipelineDuplicateHandle  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfeventpipeline/functions/pfeventpipelineduplicatehandle)

Duplicates a PFEventPipelineHandle.  

## Syntax  
  
```cpp
HRESULT PFEventPipelineDuplicateHandle(  
    PFEventPipelineHandle eventPipelineHandle,  
    PFEventPipelineHandle* duplicatedEventPipelineHandle  
)  
```  
  
### Parameters  
  
**`eventPipelineHandle`** &nbsp; PFEventPipelineHandle  
  
EventPipeline handle to duplicate.  
  
**`duplicatedEventPipelineHandle`** &nbsp; PFEventPipelineHandle*  
*output*  
  
TBD    
  
  
### Return value
Type: HRESULT
  
Result code for this API operation.
  
## Remarks  
  
Both the duplicated handle and the original handle need to be closed with PFEventPipelineCloseHandle when they are no longer needed.
  
## Requirements  
  
**Header:** PFEventPipeline.h
  
## See also  
[PFEventPipeline members](../pfeventpipeline_members.md)  

  
  
