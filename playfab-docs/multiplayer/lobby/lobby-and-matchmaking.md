---
title: Use lobby and matchmaking together
author: joannaleecy
description: Learn how to use Lobby and Matchmaking to implement a multiplayer game scenario.
ms.author: jenelleb
ms.date: "11/13/2026"
ms.topic: article
ms.service: azure-playfab
keywords: playfab, multiplayer, lobby, matchmaking, types
ms.localizationpriority: medium
---

# Use Lobby and Matchmaking Together
 
<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/multiplayer/lobby/lobby-and-matchmaking)

When you design multiplayer games, matchmaking and lobbies are often used together to help people form groups to play together. 

PlayFab Lobby and PlayFab Matchmaking help you implement a wide variety of multiplayer scenarios.

This article describes the relationship between these two services and shows how they can be used together to implement the following [game scenario](#example-scenario).

## Understand the relationship between Lobby and Matchmaking

Lobby and Matchmaking work seamlessly together to create cohesive multiplayer matchmaking experience for your title. 

* Matchmaking gathers a set of players together looking to participate in a game session.
* After matchmaking identifies a set of players, Lobby provides them with a communication medium to coordinate joining a game session together.
    * Common scenarios for lobby include sharing game server connection information, sharing client IPs for peer-to-peer games, and sharing player configurations.

### Arranged lobbies

Titles can use "Arranged Lobbies" to support easily creating lobbies for your players that are grouped together via matchmaking.

After the matchmaking ticket successfully matches a group of players, the matchmaking ticket contains a __lobbyArrangementString__. Each player can then pass the arrangement string to __PFMultiplayerJoinArrangedLobby__ to join the same lobby.

## Example Scenario

A player wants to play with other people. The player starts a multiplayer game, invites friends, and waits for others to join.

### Design specifications

* The game is open for everyone to join. 
* The initial set of players is populated via matchmaking.
* The lobby owner is able to invite friends to join.
* When the required number of players are met, all players in the lobby receive a message asking if they're ready to start the game. They have one minute to respond. The game starts after all the players confirmed that they're ready to start game. 
* If players in the lobby didn't confirm their ready-to-play status, the lobby owner can remove them as inactive players and use matchmaking to find new players to quickly replace them.
* When any player gets disconnected unexpectedly during the game, the title should find a new replacement for the dropped player through matchmaking using server backfill.
* When the game ends, all players return to the lobby. Players are awarded team achievements equally. They can either stay to start another game together or leave the lobby.

### Implementation

This section describes how to use Matchmaking and Lobby to implement the [design specifications](#design-specifications).

* [Create a match-made lobby](#create-a-match-made-lobby)
* [Send invites to friends](#send-invites-to-friends)
* [Allow people to find and join game](#allow-people-to-find-and-join-game)
* [Get player confirmation to start game](#get-player-confirmation-to-start-game)
* [Remove and replace inactive players](#remove-and-replace-inactive-players)
* [Handle a finished game](#handle-a-finished-game)

### Create a match-made lobby

Create a public lobby for a group of match-made players.

* Each player creates a matchmaking ticket with their specified matchmaking attributes.
    * To learn more, see [Specify ticket attributes](../matchmaking/ticket-attributes.md).
* All created tickets are added to a matchmaking queue be matched with one another. 
    * Tickets are matched based on rules.
    * Rules can be defined in the matchmaking queue configuration.
    * To learn more, see [Configure matchmaking queues](../matchmaking/config-queues.md).
* After matchmaking, each player joins the match-made lobby via the matchmaking ticket's __lobbyArrangementString__.
    * When joining the arranged lobby, specify that the lobby's __accessPolicy__ is __Public__ to make the lobby open.
    * For more information, see [Arranged lobbies](#arranged-lobbies).
* The first player to join the arranged lobby becomes the owner for the lobby.
* The lobby properties can be used to specify which game map a game session intends to use.
    * For more information, see [Lobby properties](lobby-properties.md).
* Use search properties to enable players to find this lobby and game session among all of the active lobbies in your title.
    * For more information, see [Search properties](define-search-keywords.md).

### Send invites to friends

Allow the lobby owner to select friends and send invites.

* Get lobby owner's friends list
* Display game UI to allow lobby owner to select friends to invite
* Send in-game invites to selected friends.
    * For more information, see [Lobby invites](lobby-invites.md).

### Allow people to find and join game

Set up the lobby's search properties to allow other players to find it

* Display all lobbies in your game UI. Your title should also provide a way to accept player's search terms.
* Use __PFMultiplayerFindLobbies__ using the player's search parameters to return a list of lobbies that match the criteria.
* After a player selects to join a game, use __PFMultiplayerJoinLobby__ to add the player to the game.

### Get player confirmation to start game 

Inform all players in the lobby that the game is ready to start

* When the required number of players are in the lobby, display game UI to get players to confirm that they're ready to start play.
* Allow the lobby owner to view these confirmation responses.

### Remove and replace inactive players 

Lobby owner has the ability to remove inactive or disconnected players and initiate matchmaking to fill up the remaining spots

* If a player disconnects or didn't respond within the given set duration (one minute), use __PFLobbyForceRemoveMember__ to remove the player.
* If your game is hosted on a game server, the game server, not a player's client, creates a backfill ticket for the open spots with [PFMultiplayerCreateServerBackfillTicket](playfabmultiplayerreference-cpp/pfmatchmaking/functions/pfmultiplayercreateserverbackfillticket.md). Backfill tickets are owned by the game server, so the server first sets its game server entity token with [PFMultiplayerSetEntityToken](playfabmultiplayerreference-cpp/pfmultiplayer/functions/pfmultiplayersetentitytoken.md). To use this function, define `PFMULTIPLAYER_INCLUDE_SERVER_APIS` before you include `PFMatchmaking.h`. Don't put game server credentials in a player client. Tickets created using this API are given priority during searching. This approach minimizes gameplay disruption. To learn more, see [Using server backfill tickets](../matchmaking/backfill-tickets.md) and [Using server backfill tickets with the Multiplayer SDK](../matchmaking/backfill-tickets-multiplayer-sdk.md).
* After joining the backfill lobby, the game's lobby owner can share the original lobby's connection string with the new backfill players and they can join the original lobby.
* Extend the game start time when appropriate.

### Handle a finished game

After the game finishes, all players return to the lobby screen to complete the game session.

* Lobbies are transient so any data from the lobby that should be persisted must be retained by each player at this point.
    * For example, some game scenarios may benefit from processing data stored in the member properties and turning that data into player achievements.
* Players who want to continue playing with the same group stay in the lobby.
* Players who want to stop playing with the same group leave the lobby with __PFLobbyLeave__ and restart the process with a new matchmaking group.

## See also

* [Create a lobby](create-a-lobby.md)
* [Lobby invites](lobby-invites.md)
* [Search properties](define-search-keywords.md)
* [Lobby properties](lobby-properties.md)
* [Using server backfill tickets in Matchmaking](../matchmaking/backfill-tickets.md)
