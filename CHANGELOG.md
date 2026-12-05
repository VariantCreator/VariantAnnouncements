# Changelog

## 1.3.2

* Updated for Valheim 1.0.32.

## 1.3.1

- Fixed missed boss defeat notices when a player's device runs the fight.
- Installed clients now share successful local altar offerings so the server can name the summoner.
- Tip preset choices and the import button now appear at the top of Messages → Tips.
- Searching for presets opens the Tips page. Returning to Tips brings the choices back into view.
- Keeps existing messages, settings and boss totals.

## 1.3.0

- Rebuilt the editor with wood panels, bronze trim and a left menu.
- Added boss summon notices naming the player who made the offering.
- Replaced native boss broadcasts with your summon and kill messages, with a fallback when credit is unavailable.
- Optional installed clients can also prevent the local native boss notice from flashing first.
- Added one-time and weekly maintenance schedules, quick times, countdown presets and a next-notice summary.
- Added vanilla, regular and HUGE tip presets with previews and duplicate-safe imports.
- Kept saved messages, schedules and boss totals. Update the server and any admin clients together.

## 1.2.0

- Grouped the editor into five sections with shorter rows of tabs.
- Added message search, collapsible appearance controls and an unsaved-changes reminder.
- Added recent message history with reasons for skipped notices.
- Added minimum-player rules for messages.
- Added personal restart warnings for players who join close to a restart.
- Added optional boss totals, saved separately for each world.
- Upcoming now shows server time, time zone and notices blocked by quiet hours or player limits.
- Keeps existing messages and schedules. Update the server and any admin clients together.

## 1.1.3

- Added boss kill messages: **{player} defeated {boss}!** Repeat kills count too.
- Group kills name the fighters credited by the game.
- Added boss message settings under **Milestones → Boss kills**.
- Added Odin Hates Litter start and completion messages under **Events → Odin Hates Litter**. Both are optional and off by default.
- Boss kills no longer send a second message for the same progression unlock.
- Uses vanilla world progress when WAP is absent.

## 1.1.2

- Added event and maintenance countdowns for a chosen date and time.
- Added weekday schedules, quiet hours and separate styles for each message.
- Added welcomes for new players and shuffled tips.
- Added milestone messages with optional WAP support.
- Added message previews, send now, duplicate, disable and undo.
- Added an Upcoming tab and spacing between messages. Important warnings go first.

## 1.1.1

- Fixed the blank admin menu and errors when opening it.
- Fixed the layout when switching tabs or adding and removing messages.
- Added color presets, text sizes from 10–64 and an appearance preview.
- Split Restarts and Maintenance into separate tabs.
- Added bold, color and size tags for messages.

## 1.1.0

- Moved the editor to Config Manager and removed the Ctrl+F8 shortcut.
- Fixed movement staying blocked after closing the editor, including with Shudnal's Config Manager.
- Fixed false "Settings changed" errors when saving to a Linux server.
- Fixed Announcements appearing as a required client mod on other mods' mismatch screens.
- Fixed problems when closing the menu alongside other mods.

## 1.0.0

- Added scheduled messages, player welcomes and restart reminders.
- Added an admin menu for message text, color, size and position.
- Added server sync so saved settings apply to everyone.
- Added time zone offsets such as `-4` and `+11`.
- Added automatic import of old ScheduledMessages settings.
