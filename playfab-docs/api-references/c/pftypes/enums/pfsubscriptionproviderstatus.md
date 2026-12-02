---
author: jasonsandlin
title: "PFSubscriptionProviderStatus"
description: "SubscriptionProviderStatus enum."
ms.author: jasonsa
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/19/2024
---

# PFSubscriptionProviderStatus  

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/c/pftypes/enums/pfsubscriptionproviderstatus)

SubscriptionProviderStatus enum.    

## Syntax  
  
```cpp
enum class PFSubscriptionProviderStatus  : uint32_t  
{  
    NoError,  
    Cancelled,  
    UnknownError,  
    BillingError,  
    ProductUnavailable,  
    CustomerDidNotAcceptPriceChange,  
    FreeTrial,  
    PaymentPending  
}  
```  
  
## Constants  
  
| Constant | Description |
| --- | --- |
| NoError | TBD   |  
| Cancelled | TBD   |  
| UnknownError | TBD   |  
| BillingError | TBD   |  
| ProductUnavailable | TBD   |  
| CustomerDidNotAcceptPriceChange | TBD   |  
| FreeTrial | TBD   |  
| PaymentPending | TBD   |  
  
  
## Requirements  
  
**Header:** PFTypes.h
  
## See also  
[PFTypes members](../pftypes_members.md)  

  
  
