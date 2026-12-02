---
title: Player Ban system
author: joannaleecy
description: Shows how to utilize the ban system exposed through the PlayFab API and Game Manager.
ms.author: jenelleb
ms.date: 06/11/2018
ms.topic: article
ms.service: azure-playfab
keywords: playfab, game manager, bans
ms.localizationpriority: medium
---

# Player ban system

<!-- xbox-archive-banner -->
> [!IMPORTANT]
> **XBOX Docs are now on docs.xbox.com!**
> This page is kept as an archive and is no longer being updated. Visit our documentation on docs.xbox.com for the latest information and updates.
>
> [Visit the latest docs on docs.xbox.com](https://docs.xbox.com/services/playfab/player-progression/player-data/player-bans)

The player ban feature allows you to restrict access to the game for certain players who break the rules. When a player ban is applied to a player, any existing player authentication tokens are invalidated and future authentication attempts made by the player will be rejected. Player bans may be permanent or temporary for a specified time range, and may be applied to a player ID or an IP address. A ban is scoped to a title and doesn't apply to any other titles in your [namespace](../../live-service-management/game-configuration/entities/index.md). 

> [!IMPORTANT]
> Starting soon, the Player Ban system will no longer support IP address bans in favor of the dedicated [IP ban system](./ip-bans.md). Please switch to the dedicated IP Ban system if you haven't already.

The following tutorial shows you how to utilize the ban system, using the PlayFab API and Game Manager.

## Identify

While your game might have a custom system to identify cheaters and rule-breakers, PlayFab offers a player-to-player reporting mechanism. In essence, you rely on your players to report other problematic players.

To let the client report a specific player, use the following snippet in your client code.

```csharp
public void ReportPlayer(string problematicPlayerId, string reason) {
    PlayFabClientAPI.ReportPlayer(new ReportPlayerClientRequest() {
        ReporteeId = problematicPlayerId,
        Comment = reason
    }, result => {
        //... Handle success
    }, error => {
        Debug.Log(error.GenerateErrorReport());
    });
}
```

This API call produces:

- A **Report Event**, which you're able to locate via the **Analytics** tool **(1)**.
- Select the **player_reported_as_abusive** event type **(2)**.
- This shows:
  - The **Event Name (3)**.
  - The reported **Player ID (4)**.

![Game Manager - Analytics - Event History](media/tutorials/game-manager-event-history-player-reported-as-abusive.png)  

## Applying bans

Once the problematic player is identified, you might apply a ban. There are two ways to apply bans: manually through Game Manager, or programmatically through code. 

### Creating a ban from Game Manager

 Your community management rep might want to apply a ban using Game Manager.

1. Navigate to the Players section.
2. Locate and select the problematic Player.
3. Navigate to the **Bans** tab.
4. Select **Add Ban** to display the **Add Ban** form.
5. Type in the **Reason** for the ban, and the desired duration. Optionally, you can **Ban** by a specific **IP ADDRESS (4)**.
6. Last, select the **ADD BAN** button.

![Game Manager - Players - Add Ban](media/tutorials/game-manager-players-add-ban.png)  

If everything is set correctly, you see a new **Ban** in the table. You might optionally remove a **Ban** manually by selecting it in the **REVOKE BANS** field.

![Game Manager - Players - Bans - Revoke Ban](media/tutorials/game-manager-players-bans-revoke-ban.png)  

### Creating a ban from a server or service

Alternatively, you might use the [Services SDK](../../sdks/playfab-sdk-intro.md) to apply a ban via code by using the snippet provided below.

```csharp
public void AddBan(string playerId, uint hours) {
    PlayFabServerAPI.BanUsers(new BanUsersRequest() {
        Bans = new List<BanRequest>() {
            new BanRequest() {
                DurationInHours = hours,
                PlayFabId = playerId,
                Reason = "Automatic ban for WH",
            }
        }
    }, result => {
        //... Handle success
    }, error => {
        Debug.Log(error.GenerateErrorReport());
    });
}
```

Bans applied via code are also displayed in the table of bans for the target player in Game Manager.

> [!NOTE]
> The PlayFab server SDK methods provide more options, such as **IP** address bans.

Each ban you apply gets an assigned ID. Consider the following Server SDK API methods for precise ban management:

- [GetUserBans](xref:titleid.playfabapi.com.server.accountmanagement.getuserbans)
- [RevokeAllBansForUser](xref:titleid.playfabapi.com.server.accountmanagement.revokeallbansforuser)
- [RevokeBans](xref:titleid.playfabapi.com.server.accountmanagement.revokebans)
- [UpdateBans](xref:titleid.playfabapi.com.server.accountmanagement.updatebans)

> [!NOTE]
> You can use CloudScript functions as part of an automated system that may ban a player. To find out more about CloudScript, see our tutorial [Writing Custom CloudScript](../../live-service-management/service-gateway/automation/cloudscript/writing-custom-cloudscript.md).

## See Also

[BanUsers](xref:titleid.playfabapi.com.server.accountmanagement.banusers)
