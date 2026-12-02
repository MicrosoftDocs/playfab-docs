---
author: jasonsandlin
title: "PFUserGoogleInfo"
description: "PFUserGoogleInfo data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFUserGoogleInfo  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pftypes/structs/pfusergoogleinfo)

PFUserGoogleInfo data model.  

## Syntax  
  
```cpp
typedef struct PFUserGoogleInfo {  
    const char* googleEmail;  
    const char* googleGender;  
    const char* googleId;  
    const char* googleLocale;  
    const char* googleName;  
} PFUserGoogleInfo;  
```
  
### Members  
  
**`googleEmail`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) Email address of the Google account.
  
**`googleGender`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) Gender information of the Google account.
  
**`googleId`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) Google ID.
  
**`googleLocale`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) Locale of the Google account.
  
**`googleName`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) Name of the Google account user.
  
  
## Requirements  
  
**Header:** PFTypes.h
  
## See also  
[PFTypes members](../pftypes_members.md)  

  
  
