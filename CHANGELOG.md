# Changelog

## 1.0.13635 (2026-12-28)

- **Sending messages on openHop.** Fixed a check in 1.0.13634 that could
  block channel messages and DMs even while the radio was connected and
  receiving messages. This also fixes Companion inside waev:outpost.
  You can keep your radio, channel and region settings.

## 1.0.13634 (2026-12-28)

Built from Waev 1.0.5 (267).

- **Channels on a hosted radio.** In **Settings › Chats & channels ›
  Channels**, open **Import public channels** to review up to 40 names
  like `#hardware`. Choose **Restore Public** to add the standard Public
  channel to a free slot. Existing channels stay in place.
- **Show channel data.** Turn this on in the same settings to see verified
  data packets in the open channel. They leave unread counts unchanged.
- **Contacts and adverts.** Review nearby discoveries before saving them,
  choose which contact types to save automatically and check the location
  in a signed advert before sharing it.
- **Radio requests.** Open a saved repeater, room server or sensor from
  the map or **Radio › Contacts**. Confirm before signing in or requesting
  status, telemetry or repeater neighbours.
- **Retry by flood.** After a failed or unconfirmed direct message, retry
  over the saved route or clear it on the shared radio and flood once. An
  unconfirmed message may arrive twice. A temporary flood region set in
  **Settings › Chats & channels › Regions** persists when you leave the page.
- **Shared radio limits.** All browsers and paired devices share an
  allowance for sends and retries. [See the limits](INSTALL.md#shared-radio-limits).

## 1.0.13624 (2026-12-27)

Built from Waev 1.0.5 (267).

- **HTTPS and shared sign-in.** [Connect through your reverse proxy](INSTALL.md#connect-your-browser)
  over WSS. In waev:outpost 1.0.0 or later, **Chat** can use your existing
  session. You can still open Waev directly with the console password.
- **Session controls.** When using Waev directly, **Settings › This
  browser › Security** offers automatic sign-out after 15 minutes, 1 hour
  or 8 hours of inactivity. **Stay signed in** keeps a session for up to
  90 days from sign-in, subject to the repeater's own expiry.
- **Channel links and history.** Select a name like `#hardware` to open the
  channel or review adding it. On openHop 1.1.5 or later with the journal on,
  **Settings › Connection › Earlier channel messages** can recover messages
  that match your current channels. They arrive as read. Previously deleted
  messages can return if their packets are still available.
- **Reconnection and unread counts.** Waev reconnects after a Wi-Fi change
  or repeater restart and keeps each companion's favourites, mutes and
  unread counts separate. Hidden conversations stop marking new messages
  as read.

## 1.0.13443 (2026-12-12)

Built from Waev 1.0.5 (266).

- **A page that can't start says why.** When Waev's engine doesn't answer,
  the page no longer waits in silence. After a few seconds it checks the
  node and names the cause: the plugin is off, the engine keeps stopping or
  has no build for the machine, your browser can't reach the engine's port,
  or the console is on another port than the plugin is set for. On Docker,
  where the engine's port usually isn't published, the page gives one
  command to copy that publishes it, and carries on by itself once the port
  answers. It keeps checking, so the screen clears when the node is ready.
  Copy details gives you a short report to pass on, with no keys or
  addresses in it.
- **Sign-in no longer waits for the engine.** The sign-in screen appears
  even when the engine is down, so a node with a problem can still be
  diagnosed.

## 1.0.13373 (2026-12-05)

Built from Waev 1.0.5 (265).

- **Edit a route from a message's path.** A direct message's Route details
  can copy its path, or the way back, as MeshCore path text, and Edit Route
  from This Path opens the new route editor with those hops. The editor also
  takes pasted path text, and asks before a pasted route replaces hops you
  already have. Nothing reaches the radio until you save.
- **Sensor alerts in Messages.** A sensor's alerts arrive as a read-only
  thread under Peers, counted in the badge and the bell like any other
  unread.
- **Companion setup links.** A meshcore://companion-setup link pasted into
  Add contact opens one sheet listing its radio settings, channels and
  contacts; nothing is written until you pick an item.
- **Find Wi-Fi companions.** node.link's Over the network form can search
  the repeater's network for MeshCore companions and fill in the one you
  choose.
- **Open at first unread.** A conversation opens at its first unread
  message; Settings › Chats can turn it off.
- **v1.19 handheld settings.** On a handheld linked over TCP or Bluetooth,
  Hardware shows its Bluetooth name and time zone, and Position source its
  GPS fix settings.
- **A ping's answer shows both readings and the round trip.** A repeater's
  Ping response now names who answered, then says how well it heard you and
  how well your radio heard it back, each with its quality word, and the
  round trip: the time from send to answer. A person's companion reports
  paths only, so its answer gains the round trip above them. On a companion
  this repeater hosts, the round trip includes the repeater's wait for a
  clear channel.
- **The badge and the bell agree.** Both count the same conversations, and
  muted channels no longer count.
- **The Peers column keeps its own header.** In three columns, the Peers
  pane no longer shows the Channels sort and actions.
- **A message history toggle is no longer lost.** On Settings › Connection,
  a toggle that landed while Waev was still reading the history could be
  ignored: the page kept the old state until the repeater's stream
  reconnected, or for up to ten minutes. The toggle's own read is now always
  made.

## 1.0.13111 (2026-11-18)

Built from Waev 1.0.5 (262).

- **Ping from a node's menu on the map.** A repeater's or a person's menu
  (right-click or long-press its row, or the ⋯ on its card) now starts with
  Ping, so it no longer takes opening Edit and scrolling. It sends only when
  you choose it, and shows the answer as Contact details does.
- **A message's relays in Path details.** For a direct message or a room
  post that repeaters carried, Path details now names each relay, as a
  channel message's does. On a companion this repeater hosts, the relays
  come from the repeater's packet log a moment after the message; if the log
  doesn't have its packet, the message keeps its hop count.
- **A relayed message no longer reads "Direct".** Path details said Direct
  for a direct message or a room post however many hops it came by. With no
  relays recorded it now says "No path evidence was recorded for this
  message."

## 1.0.13073 (2026-11-15)

Built from Waev 1.0.5 (261).

- **A ping from Contact details no longer drops the link.** On a companion
  this repeater hosts, the ping went out after the page's own action had
  ended, so the plugin's guard refused it, the ping failed and the radio
  link closed. It now goes out as your action, as a path trace does.
- **The plugin's version beside the brand.** A yellow dot beside it means
  there are notes you haven't read, or a newer release to install.
- **What's new.** The version opens the release notes: this release's
  first, the earlier ones below. Settings › This browser has it too.
- **Update from the page.** What's new asks OpenHop's plugin manager for a
  newer release and installs it, then the page reloads. A repeater without
  the manager's update support says to update from the console.

## 1.0.13063 (2026-11-15)

Built from Waev 1.0.5 (261).

- **The status holds while the radio attaches.** On a companion this
  repeater hosts, Waev takes the radio only when an action needs it. That
  short wait used to turn the status light blue and say "Connecting", as if
  the link had dropped. Now the status keeps its state, and the row or
  header you used says "Waiting for the radio" until the action runs.
- **A busy channel no longer drops the link.** A path trace, or a ping to a
  repeater, waits up to 15 seconds for the radio to take it (it was 5). The
  repeater answers only once the packet is on the air, so a busy channel or
  a spent duty cycle could outlast the old wait, which dropped the link and
  dialled again.
- With a handheld linked over TCP or Bluetooth, a message send gets the same
  15 seconds.

## 1.0.13043 (2026-11-07)

Built from Waev 1.0.5 (260).

- Settings ends with the Waev apps, just above the version line: the app
  icon, "Close the tab. Keep the mesh." and the App Store and Google Play
  badges. The badges are pictures for now, not links.

## 1.0.13042 (2026-11-07)

Built from Waev 1.0.5 (260).

- Message history is on by default. A new companion starts with it, and one
  that never had it set is turned on while a browser is open; a companion
  set off stays off. Settings › Connection has the switch, says when a
  change waits for the repeater to restart, and offers the restart.
- On openHop Repeater's development branch from November 2026, a direct
  message's retries go out as one message with one timestamp, and a
  channel's region goes with each message. On a repeater without them, a
  channel send that needs its region is refused rather than sent outside it.
- Quick messages from the composer's leading button.
- A MeshCore link in a message, or pasted into Add contact, opens Waev's own
  flow; a contact link adds the contact after you confirm.
- A retrying message shows "Retrying · n of N" with Stop Retrying.
- A direct message the companion refuses reads failed, not unconfirmed.
- The resend offer wraps a long link, a menu's button never submits its
  form, and a pen's long press opens menus as a finger's does.

## 1.0.12920 (2026-11-02)

Built from Waev 1.0.5 (259).

- Path Trace on the map: trace the path to a node and watch each leg
  answer, with its readings and the loop home. One trace runs at a time
  across the open tabs.
- A node with no kept route says how far it was heard.
- When several repeaters share a relay's short ID, the route card says so:
  One of 3 repeaters.
- A companion this repeater hosts appears at the repeater's place on the
  map. That place is used for the map only.
- A route shown on one tab's map stays on that tab.
- The map no longer draws its own repeater as heard directly.
- A trace in progress finishes even if you hide its tab, within the
  5-minute hold.
- The first load is smaller: each page's words load with that page.

## 1.0.12549 (2026-10-31)

- The bundled push module's licence names waev.app as its copyright holder.

## 1.0.12546 (2026-10-31)

The first public release of the Waev web companion, built from Waev 1.0.5
(255).

- Channels and direct messages in the browser, with each message's hops,
  size and delivery status.
- The mesh map: the nodes in view and a line to each node heard directly,
  with its signal and how recently it was heard. A message's route can be
  shown on the map.
- Settings › Connection: use a companion this repeater hosts, create one, or
  reach a handheld over the network or Bluetooth.
- Push for the Waev apps, off by default, replacing the `waev.push` plugin.
  Its data can be imported from `waev.push`.
- Light and dark appearance, desktop and phone-sized browsers.
