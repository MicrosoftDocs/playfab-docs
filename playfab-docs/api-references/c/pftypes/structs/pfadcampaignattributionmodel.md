---
author: jasonsandlin
title: "PFAdCampaignAttributionModel"
description: "PFAdCampaignAttributionModel data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFAdCampaignAttributionModel  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pftypes/structs/pfadcampaignattributionmodel)

PFAdCampaignAttributionModel data model.  

## Syntax  
  
```cpp
typedef struct PFAdCampaignAttributionModel {  
    time_t attributedAt;  
    const char* campaignId;  
    const char* platform;  
} PFAdCampaignAttributionModel;  
```
  
### Members  
  
**`attributedAt`** &nbsp; time_t  
  
UTC time stamp of attribution.
  
**`campaignId`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) Attribution campaign identifier.
  
**`platform`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) Attribution network name.
  
  
## Requirements  
  
**Header:** PFTypes.h
  
## See also  
[PFTypes members](../pftypes_members.md)  

  
  
