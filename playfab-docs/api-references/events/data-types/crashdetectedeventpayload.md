---
title: CrashDetectedEventPayload
author: valexao
description: CrashDetectedEventPayload data type.
ms.author: vorelien
ms.date: 11/13/2026
ms.topic: article
ms.service: azure-playfab
keywords: playfab, playstream events
ms.localizationpriority: medium
---

# CrashDetectedEventPayload

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/events/data-types/crashdetectedeventpayload)

## Properties

|Name|Type|Description|
| :--------------------|:-------------------|:----------------------|
|BuildId|String|The GUID string ID of the multiplayer server build that regions were updated on.|
|Region|[AzureRegion](azureregion.md)|The build region.|
|ServerId|String|The GUID string ID of the session.|
|VmId|String|The virtual machine ID the multiplayer server is located on.|
|CrashDumpUploaded|bool|If true, the crash dump was uploaded with the server's logs.|
|CrashDumpStatus|String|The reason a crash dump wasn't uploaded. If null, assume no crash dump was found.|
