# ValkyriaStaff

Staff mode, vanish, freeze, inspection and staff coordination for the Mira ecosystem.

## Downloads and compatibility

| Server target | Java | Final JAR name | Download |
| --- | --- | --- | --- |
| **Paper 1.18.2** | 17 | `MiraStaff_1.18.2.jar` | [Download 1.18.2 JAR](https://github.com/FiveSOCE/Valkyria-Staff/releases/download/dev-1.18.2/MiraStaff_1.18.2.jar) |
| **Paper 1.21.11–26.3** | Java 21 baseline; Paper 26.3 requires Java 25 | `ValkyriaStaff_1.21.11-26.3.jar` | [Download modern JAR](https://github.com/FiveSOCE/Valkyria-Staff/releases/download/valkyria-modern-1.21.11-26.3/ValkyriaStaff_1.21.11-26.3.jar) |

**Build status:** Modern build passed ([CI run 46871277033](https://github.com/FiveSOCE/Valkyria-Staff/actions/runs/46871277033)), source `f54f67b49d818b47151a9a6c9c822557ca69d131`. Published JAR SHA-256: `406e617440740649aa026d4462e136866c3ecfa111da277385d23e246e46eeec`. In-game testing remains outstanding.

**Installation:** Back up plugin data, remove older JAR copies and install only the build matching your server. Never install both builds together.

[Legacy source](https://github.com/FiveSOCE/Valkyria-Staff/tree/compat/1.18.2) · [Modern source](https://github.com/FiveSOCE/Valkyria-Staff) · [All releases](https://github.com/FiveSOCE/Valkyria-Staff/releases)

## Dependencies and installation

- Paper 1.21.11
- Java 21
- MiraCore 0.2.0 or newer
- MiraPunishments optional integration
- MiraReports optional integration
- MiraFly remains the flight authority

## How ValkyriaStaff Works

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
| `mirastaff.vanish.see` | OP | Allows seeing vanished ValkyriaStaff users. |
| `mirastaff.freeze` | OP | Allows freezing/unfreezing players. |
| `mirastaff.inspect` | OP | Allows live inventory inspection. |
| `mirastaff.chat` | OP | Allows staff chat. |
| `mirastaff.teleport` | OP | Allows staff teleport. |

## API / Integration

`StaffApi` is registered through Bukkit ServicesManager and MiraCore. It exposes staff-mode, vanish and freeze queries, programmatic freeze control, and the current persistent frozen-player set.

`StaffStateChangeEvent` provides a typed event for staff-mode, vanish and freeze transitions.

## Persistence

Persistent frozen-player state is stored in `plugins/MiraStaff/state.yml`. Staff mode and vanish are session states and intentionally clear when staff disconnect/restart.

## Migration compatibility

Legacy Staff API and event classes, commands, permission nodes and frozen-player records are retained. New permission aliases are opt-in and grant the corresponding legacy node. Existing data is copied without overwriting destination files. Conflicting initial state files block migration. Back up both directories before upgrading; do not install both JARs. Verify staff permissions and freeze enforcement on staging.
