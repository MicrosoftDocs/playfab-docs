---
author: jasonsandlin
title: "PFEventsDataConnectionDetails"
description: "PFEventsDataConnectionDetails data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 09/08/2026
---

# PFEventsDataConnectionDetails  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pfeventstypes/structs/pfeventsdataconnectiondetails)

PFEventsDataConnectionDetails data model.  

## Syntax  
  
```cpp
typedef struct PFEventsDataConnectionDetails {  
    PFEventsDataConnectionSettings const* connectionSettings;  
    bool isActive;  
    const char* name;  
    PFEventsDataConnectionStatusDetails const* status;  
    PFEventsDataConnectionType type;  
} PFEventsDataConnectionDetails;  
```
  
### Members  
  
**`connectionSettings`** &nbsp; [PFEventsDataConnectionSettings](pfeventsdataconnectionsettings.md) const*  
  
Settings of the data connection.
  
**`isActive`** &nbsp; bool  
  
Whether or not the connection is currently active.
  
**`name`** &nbsp; const char*  
*is null-terminated*  
  
The name of the data connection.
  
**`status`** &nbsp; [PFEventsDataConnectionStatusDetails](pfeventsdataconnectionstatusdetails.md) const*  
*may be nullptr*  
  
(Optional) Current status of the data connection, if any.
  
**`type`** &nbsp; [PFEventsDataConnectionType](../enums/pfeventsdataconnectiontype.md)  
  
The type of data connection.
  
  
## Requirements  
  
**Header:** PFEventsTypes.h
  
## See also  
[PFEventsTypes members](../pfeventstypes_members.md)  

  
  
