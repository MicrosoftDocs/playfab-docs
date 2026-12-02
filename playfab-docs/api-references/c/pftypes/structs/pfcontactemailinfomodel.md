---
author: jasonsandlin
title: "PFContactEmailInfoModel"
description: "PFContactEmailInfoModel data model."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFContactEmailInfoModel  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pftypes/structs/pfcontactemailinfomodel)

PFContactEmailInfoModel data model.  

## Syntax  
  
```cpp
typedef struct PFContactEmailInfoModel {  
    const char* emailAddress;  
    const char* name;  
    PFEmailVerificationStatus const* verificationStatus;  
} PFContactEmailInfoModel;  
```
  
### Members  
  
**`emailAddress`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The email address.
  
**`name`** &nbsp; const char*  
*is null-terminated*  
  
(Optional) The name of the email info data.
  
**`verificationStatus`** &nbsp; [PFEmailVerificationStatus](../enums/pfemailverificationstatus.md) const*  
*may be nullptr*  
  
(Optional) The verification status of the email.
  
  
## Requirements  
  
**Header:** PFTypes.h
  
## See also  
[PFTypes members](../pftypes_members.md)  

  
  
