# Install the Waev web companion

The Waev web companion is the openHop Repeater plugin `waev.companion`.
Install it on the repeater that serves your console.

- [Prerequisites](#prerequisites)
- [Install](#install)
- [Connect your browser](#connect-your-browser)
- [Sign in and choose a radio](#sign-in-and-choose-a-radio)
- [Check it](#check-it)
- [Shared radio limits](#shared-radio-limits)
- [Upgrade](#upgrade)
- [Reinstall the same version](#reinstall-the-same-version)
- [Move from `waev.push`](#move-from-waevpush)
- [Bluetooth handhelds](#bluetooth-handhelds)
- [Uninstall](#uninstall)
- [Troubleshooting](#troubleshooting)

## Prerequisites

- **openHop Repeater 1.1.2 or later**, the first with the plugin manager.
  Supported hosts:
  - Raspberry Pi OS 64-bit (arm64);
  - Raspberry Pi OS 32-bit (armhf);
  - Debian x64 or arm64 in an LXC container or Docker.

  Luckfox and other Buildroot images have no plugin manager. If your
  repeater's interface has no **Plugins** page, upgrade the repeater first.
- **Python 3.10 or later**, as for openHop. PyPI must be reachable while the
  wheel installs: the plugin manager fetches `httpx` and `cryptography`.
- **A trusted LAN or an HTTPS reverse proxy.** See [connection setup](#connect-your-browser).
- **Port 8791** reachable from the phones, only if you turn push on.

## Install

**From the catalogue.** In **System → Plugins**, find **Waev**
(`waev.companion`), check the version, install it and enable it. The catalogue
lists the version approved by openHop. If you need HTTPS or shared sign-in
with waev:outpost, choose Companion 1.0.13624 or later. If the catalogue
doesn't offer it yet, use the wheel below.

**From GitHub.** To install the latest release directly, follow these steps.

1. **Download** `waev_companion-<version>-py3-none-any.whl` from the
   [latest release](https://github.com/Treehouse-00/waev-companion/releases/latest).
   Check it against the release's `SHA256SUMS`, in the folder holding both:

   ```sh
   sha256sum -c --ignore-missing SHA256SUMS          # Linux
   shasum -a 256 -c --ignore-missing SHA256SUMS      # macOS
   ```

2. **Install.** In the repeater's built-in interface, open **System →
   Plugins**, choose **Install plugin wheel**, pick the `.whl`, then
   **Enable** `waev.companion`. The plugin manager creates the plugin's venv,
   fetches its dependencies from PyPI, extracts the UI and seeds
   `data/config.json` from the defaults.

## Connect your browser

**HTTP on a trusted LAN.** Open the console directly on the port openHop
listens on (8000 by default). Your browser must also reach the engine's
WebSocket port (8792 by default). In Docker, publish both ports with the
same numbers inside and out. Keep them private to your network. If you
changed the console's listening port, set `repeater.port` in Waev to match.

**HTTPS through your reverse proxy.** Companion 1.0.13624 and later use a
secure WebSocket (WSS) on the console's own address. Keep the engine port
private. Choose **Open UI** and, if the setup check appears, **Copy the
setup** for nginx, Caddy and Docker examples.

1. In **Plugins → Waev → Settings**, set `web.public_origin` to the console's
   HTTPS origin, for example `https://node.example`. Include a nonstandard
   port if needed. Omit the path and trailing slash.
2. Set `web.trusted_proxies` to a list containing the proxy address as the
   engine sees it, such as `["127.0.0.1"]` for a local proxy on the same
   host. In Docker use the proxy's address on the container network. For a
   proxy on another machine, set `web.bind` to the node's LAN address and
   limit access to the proxy.
3. Forward `/plugins/waev.companion/bridge` with WebSocket upgrade support
   and `/plugins/waev.companion/bridge/healthz` as HTTP to the engine's port.
   Preserve both paths and have the proxy set `X-Forwarded-For` to the
   client address it sees. Keep other console requests going to openHop.
4. Restart the plugin, reload the proxy and open Waev through the HTTPS
   console. The health check at `/plugins/waev.companion/bridge/healthz`
   should return `{"ok":true}`.

## Sign in and choose a radio

1. **Sign in.** Choose **Open UI** and use the repeater's console password.
   Or open **Chat** in waev:outpost 1.0.0 or later on the same repeater.
   Companion 1.0.13624 and later can use your existing waev:outpost session.
   Signing out of that shared session signs you out of both.

   When you first sign in, Waev creates an API key named `waev.companion`
   for the engine. **Settings › Connection › Engine key** then reads
   **Present**.
2. **Choose a companion** on **Settings › Connection**:
   - one of **Companions on this repeater**, confirmed with **Use**. A
     companion another app holds shows **In use**. You can still chat.
     Disconnect that app before changing radio settings;
   - **Create a companion**. The confirmation names the new MeshCore
     identity. It gets its own key and sends no advert until you send one;
   - a handheld radio, **Over the network** or **Over Bluetooth** (see
     [Bluetooth handhelds](#bluetooth-handhelds)).

   Nothing is chosen for you, not even the only companion.

## Check it

`GET /api/plugins/runtime?id=waev.companion`, or the plugin's
`data/runtime.json`, should show:

- `"engine": "running"`;
- `"bridgePort": 8792` (or your configured engine port);
- `"apiToken": "present"`;
- `"testBuild": false`.

The plugin's **Logs** action shows its logs.

## Shared radio limits

All browsers and paired devices using this plugin share a limit of 8 outgoing
packets in 5 seconds and 24 in a minute. Each action can use at most 16 packets,
including retries and message parts. Sending an advert or broadcasting a
contact also starts a shared five-minute cooldown for those two actions.

Companion reserves up to three packets for a remote status or telemetry
request because the radio can retry it. A trace counts as one local packet.
These limits apply to requests from this plugin. Other radios can relay
packets independently.

If you hit a limit, check delivery before retrying. Companion does not queue
blocked packets for later. You can keep reading messages. Stopping the plugin
cancels pending sends. Packets already handed to the radio cannot be recalled.

On a linked handheld, an automatic flood retry can clear the saved route
before the limit stops the retry. Check the route before sending again.
On a hosted radio, clearing a saved route requires your confirmation.

## Upgrade

For catalogue installs, check **Plugins** for the latest approved update.
For a wheel uploaded from GitHub, Waev reports **Local install**. Download
the new wheel, choose **Install plugin wheel** and restart the plugin if
it's still running the earlier version. Reload the page to use the new UI.

Everything under `data/` stays: the engine's history, its key, the companion
choice (`link.json`) and push. Moving from a test build works the same way.

## Reinstall the same version

Installing a wheel whose version is already installed changes only the UI
files. To reinstall the same version and keep your data:

1. In **Plugins**, **Disable** then **Uninstall** `waev.companion`. Leave
   **Also delete persistent data directory** unticked. The repeater removes
   the release and its venv, and keeps `data/` and `logs/`.
2. Install the wheel again, **Enable** it, and open Waev. The engine's
   history, its key, `link.json` and push are where they were.

## Move from `waev.push`

Push is part of `waev.companion` and is off by default. A guard keeps the two
plugins from sending one push twice.

1. Install and set up `waev.companion` as above. While `waev.push` is
   enabled, **Settings › Push to Waev apps** says **Blocked:
   Waev Push is on**. While the engine key is missing it says **Blocked:
   can't check for Waev Push**.
2. In **Plugins**, **Disable** `waev.push`. Do not uninstall it yet.
3. In Waev, on **Push to Waev apps**, choose **Import from Waev Push**. It
   copies the old database and its keys, then verifies the copy. It never
   changes the old plugin's data. Phones keep the same port and secret, so
   they keep working without registering again.
4. Choose Apple and Android. The platforms that have registered devices are
   already selected.
5. Check that a phone receives a push. Then **Uninstall** `waev.push`. Tick
   **Also delete persistent data directory** only when you no longer want its
   data.

To go back, turn both switches off in Waev first, then enable `waev.push`
again.

## Bluetooth handhelds

- BlueZ 5.66 or later. Raspberry Pi OS Bookworm ships it; check with
  `bluetoothctl --version`.
- The plugin's service user in the `bluetooth` group, which Debian's D-Bus
  policy requires:

  ```sh
  sudo usermod -aG bluetooth repeater
  sudo systemctl restart openhop-plugin-manager
  ```

  A group change reaches only processes started after it.

Pairing keeps its bond in BlueZ, not in Waev. Removing the plugin leaves the
bond; remove it with `bluetoothctl remove <address>`.

## Uninstall

- In **Plugins**, **Disable** then **Uninstall** `waev.companion`, or call
  `DELETE /api/plugins/waev.companion`. This keeps `data/` and `logs/`: the
  config, the engine's history, its key, `link.json` and push's database.
- To remove everything, tick **Also delete persistent data directory**, or add
  `?delete_data=true`.
- Revoke the engine's key in **System → Configuration → Access → API Tokens**
  (`waev.companion`). Waev revokes a key only when it replaces one it made
  itself, so uninstalling leaves the key in place.
- A companion created through Waev is an openHop companion. It stays in the
  repeater's configuration until you remove it there.

## Troubleshooting

| What you see | What to check |
|---|---|
| The page loads but never connects | On HTTP, check the console and engine ports. On HTTPS, check the version, origin, proxy routes and WebSocket upgrade in [connection setup](#connect-your-browser). |
| The install fails while fetching packages | The repeater must reach PyPI during the install. |
| **Engine key** reads missing | Sign in again: the page makes the key with your session. |
| A companion shows **In use** | Chat is still available. Disconnect the other app to change radio settings. |
| **Over Bluetooth** cannot connect | Check the BlueZ version and the `bluetooth` group above, then restart the plugin manager. |
| No **Plugins** page | The repeater predates the plugin manager. Upgrade the repeater first. |

Still stuck? Open an [issue](https://github.com/Treehouse-00/waev-companion/issues)
with the plugin version, your repeater's version and the plugin's logs.
