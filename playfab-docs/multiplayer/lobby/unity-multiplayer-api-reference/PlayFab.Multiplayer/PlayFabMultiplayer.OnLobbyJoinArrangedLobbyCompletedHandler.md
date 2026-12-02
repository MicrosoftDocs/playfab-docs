---
author: vicodex
title: PlayFabMultiplayer.OnLobbyJoinArrangedLobbyCompletedHandler
description: PlayFabMultiplayer.OnLobbyJoinArrangedLobbyCompletedHandler
ms.author: victorku
ms.topic: reference
ms.service: azure-playfab
ms.date: 11/23/2021
---

# PlayFabMultiplayer.OnLobbyJoinArrangedLobbyCompletedHandler delegate

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/)

Handler for when the operation started by a previous call to [`JoinArrangedLobby`](PlayFabMultiplayer/JoinArrangedLobby.md) completed.

```csharp
public delegate void OnLobbyJoinArrangedLobbyCompletedHandler(Lobby lobby, PFEntityKey newMember, 
    int result);
```

| parameter | description |
| --- | --- |
| lobby | The lobby involved with the operation. |
| newMember | The local member entity provided to the call associated with this state change which is joining this lobby. |
| result | Indicates that the JoinArrangedLobby operation Succeeded or provides the reason that it failed. |

## Remarks

[`OnLobbyMemberAdded`](PlayFabMultiplayer/OnLobbyMemberAdded.md) event fires anytime any member is added to the lobby (remote or local). [`OnAddMemberCompleted`](PlayFabMultiplayer/OnAddMemberCompleted.md) event only fires when you invoke [`AddMember`](Lobby/AddMember.md) which allows you to add additional members to the lobby. The first local member was the one who created the lobby, it will fire the [`OnLobbyCreateAndJoinCompleted`](PlayFabMultiplayer/OnLobbyCreateAndJoinCompleted.md) event. If the local member is using [`JoinLobby`](PlayFabMultiplayer/JoinLobby.md), it will fire the [`OnLobbyJoinCompleted`](PlayFabMultiplayer/OnLobbyJoinCompleted.md) event. If the local member is using [`JoinArrangedLobby`](PlayFabMultiplayer/JoinArrangedLobby.md), it will fire the [`OnLobbyJoinArrangedLobbyCompleted`](PlayFabMultiplayer/OnLobbyJoinArrangedLobbyCompleted.md) event.

## See Also

* class [Lobby](Lobby.md)
* class [PFEntityKey](./PFEntityKey.md)
* class [PlayFabMultiplayer](./PlayFabMultiplayer.md)
* namespace [PlayFab.Multiplayer](../PlayFabMultiplayerSDK.md)

