---
author: jasonsandlin
title: "PFPushNotificationRegistrationModel"
description: "PFPushNotificationRegistrationModel data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFPushNotificationRegistrationModel  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pftypes/structs/pfpushnotificationregistrationmodel)

PFPushNotificationRegistrationModel data model.  

## Syntax  
  
```cpp
typedef struct PFPushNotificationRegistrationModel {  
    const char* notificationEndpointARN;  
    PFPushNotificationPlatform const* platform;  
} PFPushNotificationRegistrationModel;  
```
  
### Members  
  
**`notificationEndpointARN`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) Notification configured endpoint.
  
**`platform`** &nbsp; [PFPushNotificationPlatform](../enums/pfpushnotificationplatform.md) const*  
*may be nullptr*  
  
(Optional) Push notification platform.
  
  
## Requirements  
  
**Header:** PFTypes.h
  
## See also  
[PFTypes members](../pftypes_members.md)  

  
  
