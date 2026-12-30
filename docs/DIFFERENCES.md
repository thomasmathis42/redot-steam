# Differences from GodotSteam

RedotSteam has every class, method, signal, constant, and property in GodotSteam 4.21. This page lists what was
added and what behaves differently.

## Added

- The `fileLoadDialogResponse()` and `getMarketEligibility()` methods
- The `html_browser_restarted` signal
- Eleven Switch 2 button constants, which start with `INPUT_ACTION_ORIGIN_SWITCH2_`

## In the editor

- **Restart after installing.** The first time Redot finds the addon, scripts can't use names like `Steam` until
  you restart the editor. This avoids a Redot crash.
- **Update checks are off by default.** To turn them on, use
  `steam/updates/redotsteam/check_for_updates` in Project Settings.

## Doesn't work

`createMouseCursor()` reports an error and returns an empty `Dictionary`, because it has no way to take the
picture for the cursor.

## Multiplayer limits

These settings are in Project Settings under `steam/multiplayer_peer/`. They apply to each
`SteamMultiplayerPeer`.

| Setting | Default | Allowed values | What it does |
| --- | --- | --- | --- |
| `max_message_size` | 524288 bytes | 1024 to 524288 | Largest message you can send or receive. Steam closes connections that send more. Use the same value for every player. |
| `max_queued_packets` | 256 | 1 or more | How many received messages can wait to be read. |
| `max_queued_bytes` | 8388608 bytes | 65536 to 1073741824 | How much received data can wait to be read. It can go over by up to one message. |
| `max_pending_connections` | 32 | 1 to 4096 | How many players can be in the middle of connecting. New incoming connections are refused above this. |
| `handshake_timeout_ms` | 15000 | 1000 to 120000 | How long a player has to finish connecting. |

When the waiting messages reach a limit, RedotSteam stops reading new ones until your game catches up. Steam holds
the rest. This also pauses new connections.

If your lobbies have more than about 24 players, raise `max_pending_connections`.

## Multiplayer behavior

- **Peer IDs are checked.** An ID must be a positive 32-bit number that isn't already in use. Only the host you
  joined can be peer `1`. Connections that break these rules are closed without a `peer_connected` signal.
- **Bad first messages close the connection.**
- **Forced disconnects are silent.** If you disconnect a player with force, you don't get a `peer_disconnected`
  signal, and their unread messages are dropped. You still get the signal when a player leaves or is
  disconnected normally.
- **Channels are checked.** `SteamPacketPeer` accepts channels from `0` up to one less than `max_channels`, which
  is `4` by default. Other channels return `ERR_INVALID_PARAMETER`.
