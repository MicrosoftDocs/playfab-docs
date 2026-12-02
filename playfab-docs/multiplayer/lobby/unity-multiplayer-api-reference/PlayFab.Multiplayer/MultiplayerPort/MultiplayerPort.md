---
author: nassosterz-ms
title: MultiplayerPort
description: MultiplayerPort constructor
ms.author: aterzakis
ms.topic: reference
ms.service: azure-playfab
ms.date: 08/18/2022
---

# MultiplayerPort constructor

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/multiplayer/lobby/unity-multiplayer-api-reference/PlayFab.Multiplayer/MultiplayerPort/MultiplayerPort)

A port used by a PlayFab Multiplayer Server.

```csharp
public MultiplayerPort(string name, uint num, MultiplayerProtocolType protocolType)
```

| parameter | description |
| --- | --- |
| name | The name of the port as specified in the PlayFab Game Manager server settings. |
| num | The number for the port. |
| protocolType | The protocol for the port. |

## See Also

* enum [MultiplayerProtocolType](../MultiplayerProtocolType.md)
* class [MultiplayerPort](../MultiplayerPort.md)
* namespace [PlayFab.Multiplayer](../../PlayFabMultiplayerSDK.md)

