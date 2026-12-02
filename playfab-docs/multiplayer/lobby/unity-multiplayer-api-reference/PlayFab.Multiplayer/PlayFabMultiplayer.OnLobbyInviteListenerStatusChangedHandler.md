---
author: vicodex
title: PlayFabMultiplayer.OnLobbyInviteListenerStatusChangedHandler
description: PlayFabMultiplayer.OnLobbyInviteListenerStatusChangedHandler
ms.author: victorku
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/23/2021
---

# PlayFabMultiplayer.OnLobbyInviteListenerStatusChangedHandler delegate

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/)

Handler for when an invite listener's status has changed.

```csharp
public delegate void OnLobbyInviteListenerStatusChangedHandler(PFEntityKey listeningEntity, 
    LobbyInviteListenerStatus newStatus);
```

| parameter | description |
| --- | --- |
| listeningEntity | The entity associated with the invite listener. |
| newStatus | Value representing the current status of an invite listener. |

## See Also

* class [PFEntityKey](./PFEntityKey.md)
* enum [LobbyInviteListenerStatus](LobbyInviteListenerStatus.md)
* class [PlayFabMultiplayer](./PlayFabMultiplayer.md)
* namespace [PlayFab.Multiplayer](../PlayFabMultiplayerSDK.md)

