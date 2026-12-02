---
title: VmGameCertificatesDeployedEventPayload
author: valexao
description: VmGameCertificatesDeployedEventPayload data type.
ms.author: vorelien
ms.date: 12/30/2025
ms.topic: article
ms.service: azure-playfab
keywords: playfab, playstream events
ms.localizationpriority: medium
---

# VmGameCertificatesDeployedEventPayload

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/api-references/events/data-types/vmgamecertificatesdeployedeventpayload)

## Properties

|Name|Type|Description|
| :--------------------|:-------------------|:----------------------|
|BuildId|String|The GUID string ID of the build.|
|Region|[AzureRegion](azureregion.md)|The build region.|
|VmId|String|The ID of the virtual machine that was assigned.|
|GameCertificates|[List\<GameCertificateDeployed>](gamecertificatedeployed.md)|The list of game certificates deployed.|
