---
author: jasonsandlin
title: "PFEvent"
description: "Event to be uploaded to PlayFab."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFEvent  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfeventpipeline/structs/pfevent)

Event to be uploaded to PlayFab.  

## Syntax  
  
```cpp
struct PFEvent {  
    PFEntityKey const* entity;  
    const char* eventNamespace;  
    const char* name;  
    const char* clientId;  
    const char* payloadJson;  
}  
```
  
### Members  
  
**`entity`** &nbsp; PFEntityKey const*  
*may be nullptr*  
  
Entity associated with the event. If null, the event will apply to the calling entity.
  
**`eventNamespace`** &nbsp; const char*  
*is null-terminated*  
  
The namespace in which the event is defined.
  
**`name`** &nbsp; const char*  
*is null-terminated*  
  
The name of the event.
  
**`clientId`** &nbsp; const char*  
*is null-terminated*  
  
Client assigned identifier associated with event. Not required but may be useful for tracking or tracing. If a clientId is not provided, the SDK will automatically assign one.
  
**`payloadJson`** &nbsp; const char*  
*is null-terminated*  
  
Arbitrary JSON data associated with the event.
  
  
## Requirements  
  
**Header:** PFEventPipeline.h
  
## See also  
[PFEventPipeline members](../pfeventpipeline_members.md)  

  
  
