
## Version-specific source branches

- **Modern Paper 1.21.11 and newer:** [main](https://github.com/FiveSOCE/Mira-Staff/tree/main) (existing implementation, retained unchanged).
- **Legacy Paper 1.18.2 / Java 17:** [compat/1.18.2](https://github.com/FiveSOCE/Mira-Staff/tree/compat/1.18.2) (migration branch, with an automated compile check).

**Important:** The legacy branch explicitly targets the Paper 1.18.2 API, but runtime support and working release downloads are **not yet verified**. Do not substitute the modern JAR for the legacy version. The build workflow must pass and 1.18.2 server testing must be completed before this can be marked a supported release.

# MiraStaff

## Download

**Latest compatibility release: v0.1.2**

[**Download MiraStaff-0.1.2.jar**](https://github.com/FiveSOCE/Mira-Staff/releases/download/v0.1.2/MiraStaff-0.1.2.jar)

[View all releases](https://github.com/FiveSOCE/Mira-Staff/releases)

## Requirements / Dependencies

- Paper 1.21.11
- Java 21
- MiraCore 0.2.0 or newer
- MiraPunishments optional integration
- MiraReports optional integration
- MiraFly remains the flight authority

## How MiraStaff Works

Staff members can toggle staff mode and use moderation utilities without duplicating punishment/report systems. Vanished staff are hidden from players without `mirastaff.vanish.see`. Frozen-player state persists to `plugins/MiraStaff/state.yml`, so a restart cannot silently clear an active staff freeze. Frozen disconnects are broadcast to staff and recorded through MiraCore audit history.

v0.1.1 registers `StaffApi` through Bukkit and MiraCore, audits staff-mode, vanish, freeze, inventory inspection, staff teleports and staff chat actions, and emits `StaffStateChangeEvent` for staff-mode/vanish/freeze state changes. Staff teleports use Paper's async teleport API, and inspection avoids pointless self-inspection.

Staff mode intentionally does not own flight state. MiraFly remains the single flight authority for Mira-managed flight.

## Commands

| Command | Permission | What it does |
| --- | --- | --- |
| `/staff` | `mirastaff.use` | Toggles staff mode. |
| `/vanish` | `mirastaff.vanish` | Toggles staff vanish. |
| `/freeze <player>` | `mirastaff.freeze` | Freezes or unfreezes the selected online player. |
| `/inspect <player>` | `mirastaff.inspect` | Opens the selected player's live inventory. |
| `/stafftp <player>` | `mirastaff.teleport` | Teleports the staff member to the selected player. |
| `/staffchat <message>` | `mirastaff.chat` | Sends a private staff-chat message. |
| `/staffstatus <player>` | `mirastaff.use` | Shows staff-mode, vanish and freeze state. |

Alias: `/sc` for `/staffchat`.

## Permissions

| Permission | Default | What it does |
| --- | --- | --- |
| `mirastaff.use` | OP | Allows staff mode and state inspection. |
| `mirastaff.vanish` | OP | Allows vanish. |
| `mirastaff.vanish.see` | OP | Allows seeing vanished MiraStaff users. |
| `mirastaff.freeze` | OP | Allows freezing/unfreezing players. |
| `mirastaff.inspect` | OP | Allows live inventory inspection. |
| `mirastaff.chat` | OP | Allows staff chat. |
| `mirastaff.teleport` | OP | Allows staff teleport. |

## API / Integration

`StaffApi` is registered through Bukkit ServicesManager and MiraCore. It exposes staff-mode, vanish and freeze queries, programmatic freeze control, and the current persistent frozen-player set.

`StaffStateChangeEvent` provides a typed event for staff-mode, vanish and freeze transitions.

## Persistence

Persistent frozen-player state is stored in `plugins/MiraStaff/state.yml`. Staff mode and vanish are session states and intentionally clear when staff disconnect/restart.

## Building

```bash
gradle clean build
```

The output JAR is created in `build/libs/`.
