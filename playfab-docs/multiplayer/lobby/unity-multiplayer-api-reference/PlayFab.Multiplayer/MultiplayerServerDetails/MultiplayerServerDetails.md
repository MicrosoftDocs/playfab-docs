---
author: nassosterz-ms
title: MultiplayerServerDetails
description: MultiplayerServerDetails constructor
ms.author: aterzakis
ms.topic: reference
ms.service: azure-playfab
ms.date: 08/18/2022
---

# MultiplayerServerDetails constructor

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/multiplayer/lobby/unity-multiplayer-api-reference/PlayFab.Multiplayer/MultiplayerServerDetails/MultiplayerServerDetails)

Details about a PlayFab Multiplayer Server.

```csharp
public MultiplayerServerDetails(string fqdn, string ipv4Address, IList<MultiplayerPort> ports, 
    string region)
```

| parameter | description |
| --- | --- |
| FQDN | The fully qualified domain name of the virtual machine that's hosting this multiplayer server. |
| ipv4Address | The IPv4 address of the virtual machine that's hosting this multiplayer server. |
| ports | The ports the multiplayer server uses. |
| region | The server's region. |

## See Also

* class [MultiplayerPort](../MultiplayerPort.md)
* class [MultiplayerServerDetails](../MultiplayerServerDetails.md)
* namespace [PlayFab.Multiplayer](../../PlayFabMultiplayerSDK.md)

