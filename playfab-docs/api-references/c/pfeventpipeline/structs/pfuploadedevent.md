---
author: jasonsandlin
title: "PFUploadedEvent"
description: "Event that has been uploaded to PlayFab. Associates the service assigned ID with the clientId provided when the event was emitted."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFUploadedEvent  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfeventpipeline/structs/pfuploadedevent)

Event that has been uploaded to PlayFab. Associates the service assigned ID with the clientId provided when the event was emitted.  

## Syntax  
  
```cpp
struct PFUploadedEvent {  
    const char* clientId;  
    const char* serviceId;  
}  
```
  
### Members  
  
**`clientId`** &nbsp; const char*  
*is null-terminated*  
  
Id assigned by the client prior to the event being uploaded.
  
**`serviceId`** &nbsp; const char*  
*is null-terminated*  
  
Unique Id assigned by the PlayFab server for the event.
  
  
## Requirements  
  
**Header:** PFEventPipeline.h
  
## See also  
[PFEventPipeline members](../pfeventpipeline_members.md)  

  
  
