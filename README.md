<p align="center">
  <img src="docs/images/waev-companion-card.jpg" alt="Waev openHop companion: a message reaches Ridge Base across three repeaters on the mesh map, and the reply goes back" width="100%">
</p>

<h1 align="center">Waev web companion</h1>

<p align="center">Your MeshCore mesh, in any browser on your network.<br>Served by your <a href="https://github.com/openhop-dev/openhop_repeater">openHop Repeater</a>. Nothing else to run.</p>

<p align="center">
  <a href="https://github.com/Treehouse-00/waev-companion/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/Treehouse-00/waev-companion?label=plugin&color=595fb4"></a>
  <a href="INSTALL.md"><img alt="openHop Repeater 1.1.2 or later" src="https://img.shields.io/badge/openHop_Repeater-1.1.2%2B-333333"></a>
  <a href="LICENSE"><img alt="Licence: free to use" src="https://img.shields.io/badge/licence-free_to_use-595fb4"></a>
</p>

<p align="center">
  <a href="#install">Install</a> ·
  <a href="#what-you-get">What you get</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#your-data">Your data</a> ·
  <a href="#releases">Releases</a> ·
  <a href="#support">Support</a>
</p>

<br>

Waev is a MeshCore companion for iPhone, Mac and Android. This plugin puts the
same engine on your repeater and serves Waev to any browser on your network:
channels and direct messages, the mesh map, and every setting a companion
needs. Open **Chat** in waev:outpost to use your existing sign-in, or open
Waev on its own and sign in with your repeater's console password.

## Install

1. In openHop's **System → Plugins**, install **Waev** (`waev.companion`) from the catalogue. If the version you need is newer, [install the latest wheel](INSTALL.md#install) from GitHub.
2. Enable the plugin. Choose **Open UI** or open **Chat** in waev:outpost on the same repeater.
3. Choose a radio in **Settings › Connection**.

Requires openHop Repeater 1.1.2 or later on a Raspberry Pi or Debian host.
For HTTPS and shared sign-in with waev:outpost 1.0.0 or later, use Companion
1.0.13624 or later. See [connection setup](INSTALL.md#connect-your-browser)
for trusted LANs and HTTPS reverse proxies.

## What you get

<img src="docs/images/chat.jpg" alt="A channel conversation: each message shows its hops and size" width="100%">

**Chat that shows the mesh.** Channels and direct messages, with every
message's hops and size and how far your own got. Search, favourites, mute
and unread counts.

<img src="docs/images/map.jpg" alt="The mesh map: a line to each node heard directly, labelled with its signal" width="100%">

**A map of who hears whom.** Every node in view, with a line to each one your
radio heard directly: its width is the signal, its strength is how recently.
Show a message's route on the map, filter by kind, and browse what's near.

<img src="docs/images/connection.jpg" alt="Settings › Connection: the companions this repeater hosts, creating one, and handheld radios" width="100%">

**Any radio you have.** Use a companion your repeater already hosts, create a
new one with its own identity, or reach a handheld over the network or
Bluetooth. Nothing is chosen for you.

<p align="center">
  <img src="docs/images/chat-light.jpg" alt="The chat in light appearance" width="49%">
  <img src="docs/images/map-light.jpg" alt="The map in light appearance" width="49%">
</p>

**Light and dark, desk and pocket.** The page fits a monitor and a phone, and
keeps the appearance and language you choose.

**Push for the Waev apps**, off until you turn it on. It replaces the
`waev.push` plugin and imports its registrations.

<sub>Screenshots show Waev's built-in demo data.</sub>

## How it works

The plugin runs the Waev engine beside your repeater, as its own service.
The repeater serves the page at `/plugins/waev.companion/`. Over HTTPS, your
reverse proxy forwards a secure WebSocket on the console's own address to
the engine. On a trusted LAN over HTTP, the browser connects to the engine
directly on port 8792 by default.

When another app holds a hosted companion, you can still chat. To change
radio settings, disconnect that app first. Reading messages in the browser
leaves the phone’s message queue intact.

Browser tabs and paired devices share [radio send limits](INSTALL.md#shared-radio-limits).
Reading messages uses none of that allowance. The plugin stores recent send
times on the repeater to keep limits in effect across restarts.

## Your data

The plugin keeps chat history, the companion choice, the engine's API key
and any push registrations in its `data/` folder on the repeater. If you
choose **Stay signed in**, this browser keeps your session. Only use this
option on a trusted device.

Optional push notifications are encrypted end to end before Waev's relay
passes them to Apple or Google. The map loads tiles from
[Maptoolkit](https://www.maptoolkit.org/) in your browser.

Waev connects to independent, user-operated MeshCore networks. It does not
operate or moderate them; messages may be relayed or stored by other
participants, identities can change, and what's transmitted cannot be
recalled. Waev gives you local filtering, blocking, hiding and reporting.
[Communication Safety & Acceptable Use](https://support.waev.app/acceptable-use/)
says more.

## Releases

Each [release](https://github.com/Treehouse-00/waev-companion/releases)
carries the wheel, its `SHA256SUMS`, `THIRD_PARTY_NOTICES.md`, and notes
naming the exact source commit it was built from. Waev's source isn't
public; [RELEASE.md](RELEASE.md) explains the version numbers, how a release
is built and how to check a download. [CHANGELOG.md](CHANGELOG.md) lists
what changed.

## Support

Open an [issue](https://github.com/Treehouse-00/waev-companion/issues), or
write to [admin@waev.app](mailto:admin@waev.app). Include the plugin version,
your repeater's version, and what the plugin's **Logs** action shows.

## Licence

Free to download, install and use under the
[Waev web companion licence](LICENSE). Not open source. Bundled third-party
components keep their own licences, listed in each release's
`THIRD_PARTY_NOTICES.md`.

<p align="center"><sub>Maintained by Treehouse · <a href="https://waev.app">waev.app</a></sub></p>
