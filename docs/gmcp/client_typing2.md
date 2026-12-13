---
sidebar_label: Client.Typing (Variant B)
---
# The `Client.Typing` package (B)

**Source**: Taranion (based on proposal from Mercutio)

This is a proposal and request for comments only.
Discuss on "Multi User Dungeon" Discord or on [Github Discussions](https://github.com/taranion/mudstandards/discussions/13)

## Motivation

Many chat programs show "Wren is typing..." while someone writes a reply. Roleplay on a MUD needs it more. A pose can take minutes to write, and the players waiting for it cannot tell whether someone is writing or has gone quiet.

In addition to that, some clients may support typing in multiple input areas - e.g. one for a pose, another for a quick response on a channel in the meantime. The typing activity can therefore be related to a specific scope.

The goal of this package is to **a)** indicate a typing state and **b)** the scope within the state is valid.

## States

Following the [typing states from IRC](https://ircv3.net/specs/client-tags/typing) , there are 3 different states:

* **`active`**- The user is actively typing. The client should repeat this state **continously** after a given `interval` while the user is typing.
* **`paused`** - The user hasn't typed (in the given scope) in the last `interval` seconds, but the input buffer hasn't been cleared.
* **`done`** - The user cleared the input buffer, either by finalizing/sending the message or by deleting everything.

## Scopes

Scopes are the different contexts in which the typing might happen. A user might be active in different windows/frames or within a different command. Examples:

* A user typing `say Hel` is in a scope that transmits to the local room.
* A user typing `gossip Good Mor` is in a scope of a global gossip channel.
* A user typing in a specific pose area of a client, might be active in a current scene scope.

Names for scopes vary and depend on the server. For a client to know which scope the user is currently typing in, it must check either the first command word - or associate the input area with a specific scope. For this purpose the server can inform the client about a command prefix to scope mapping.

## Overview

The following diagram should give a brief overview over the protocol design. The commands will be explained a bit later.

`````mermaid
sequenceDiagram
    Client A-->>Server: core.supports.add
    Server->>Client A: client.typing.configure
    Note over Client A, Server: During session
    Client A->>Server: client.typing.state (typing=active)
    Server->>Client B: client.typing.event (typing=active)
    Server->>Client C: client.typing.event (typing=active)
    Client A->>Server: client.typing.state (typing=paused)
    Server->>Client B: client.typing.event (typing=paused)
    Server->>Client C: client.typing.event (typing=paused)
    Note over Server,Client C: Client C opts out of receiving updates
    Client C-->>Server: core.supports.remove
    Client A->>Server: client.typing.state (typing=active)
    Server->>Client B: client.typing.event (typing=active)
    Client A->>Server: client.typing.state (typing=done)
    Server->>Client B: client.typing.event (typing=done)

`````

## Privacy and Consent

By indicating support for the GMCP package `client.typing`, the client indicates it's wish to receive typing events from the server.  Though uncommon, the client can revoke that consent by removing support for the GMCP package.

The client should not send state information to the server, until the server responded with a initial configuration command. After that the client *can* send updates, but can decide not to do that. If the user decides to enter a *private mode*, the client simply stops to send state events.

## Commands

### `client.typing.configure`

Direction: Server to client

This command is used by the server to

1. Inform the client that he might start sending state events.
2. Configure the command with timeouts and intervals.
3. Configure the scope detection on the client

#### Example

```json
client.typing.configure {
    "repeat": 5,
    "idle": 10,
    "scopes": {
        "room": ["say","speak"],
        "scene": ["pose"],
        "channel_gossip": ["gossip"]
    },
    "blocked": {
        "channel_auction": ["auction"]
    }
}
```

#### Parameters

| Property | Type    | Required | Description                                                  |
| -------- | ------- | -------- | ------------------------------------------------------------ |
| repeat   | integer | Optional | Seconds between repeats while the player goes on typing. 10 when absent |
| idle     | integer | Optional | Seconds without a keystroke after which the client reports that typing stopped or paused. 10 when absent. A game with long poses may ask for more |
| scopes   | array   | Optional | List of key-value pairs, where the key is a scope identifier and the value is the array of command prefixes associated with that scope. |
| blocked  | array   | Optional | Like `scopes`, but for scopes that are forbidden to send events for. It tells the client how to detect the scopes the server is *not* interested in. |

A server that takes part sends `configure` even when it has nothing to change from the defaults, as `client.typing.configure {}`. A client ignores properties it does not know, so later versions can add settings.

This command can be repeated by the server any time to change the configuration.

### `client.typing.configured`

Direction: Client to Server

This command is sent by the client to echo the server the scopes he has set up and is willing to send and receive typing events for. 

#### Example

`````json
client.typing.configured {
	scopes: ["room","scene"]
}
`````

#### Parameters

| Property | Type         | Required | Description                                                  |
| -------- | ------------ | -------- | ------------------------------------------------------------ |
| scopes   | String array | Optional | The scopes the client is interested in receiving from the server.<br />If missing, it is assumed that the client wants ALL scopes (blocked too) the server mentioned in `configure` |

This command can by repeated anytime by the client to indicate interest in which event scopes the client is willing to receive.

If the command isn't sent, the server may still sent `event`s, assuming the client is interested in everything. 

### `client.typing.state`

Direction: Client to Server

This event is sent by the client to inform the server of the user`s current activity.

#### Example

`````json
client.typing.state {
    "state": "active",
    "since": 1764371000000,
    "scope": "scene"
}
`````

#### Parameters

| Property | Type                   | Required                                      | Description                                                  |
| -------- | ---------------------- | --------------------------------------------- | ------------------------------------------------------------ |
| state    | [active\|paused\|done] | **Mandatory**                                 | The current typing state of the user                         |
| since    | integer                | **Mandatory** with <br />"paused" or "active" | When this stretch of typing started, in milliseconds since 1970-01-01 UTC. |
| scope    | string                 | **Optional**                                  | Identifier of the scope the client detected. Must match one of the scopes from the `configure` command |

If scopes have been configured the client should only start sending `state` events when the first word/token matches a configured scope prefix - or the input field that the user types in can be directly mapped to a scope.

If no scopes have been configured or supported, the client can decide when to start sending events (first keystroke or after a minimal length of the input buffer). It is then up to the server to decide what to do with those events and how to pass them on.

#### Implementation note

A client that wants to ignore scopes can do that by simply not setting the property. A server that wants to ignore scopes should not add them in the `configure` command and ignore the `scope` property of received `state` events (and not pass them on).

### `client.typing.event`

Direction: Server to receiving clients

With this event the server informs all  relevant clients about the typing states of users currently relevant to the client user. The server must only send in certain intervals and aggregate state information. For example when multiple user are typing in a global channel (like OOC, gossip ...) this command must include all those users updates in a single event which is send to all willing receivers of the channel that indicated support for this GMCP package.

#### Example

`````json
client.typing.event {
  {
    "name": "Wren",
    "id" : "08a08da8-f387-4e52-8189-2202b7f9ea3d",
    "state": "active",
    "since": 1764371000000,
    "scope": "room"
  },
  {
    "name": "Taranion",
    "id" : "b798e4f5-d86a-4907-8151-823f1df24706",
    "state": "paused",
    "since": 1764371000000,
    "scope": "channel_gossip"
  }
}
`````

#### Parameters per user

| Property | Type                   | Required      | Description                                                  |
| -------- | ---------------------- | ------------- | ------------------------------------------------------------ |
| name     | string                 | **Mandatory** | The typer's name as the receiving player would see it. UTF-8, no color codes |
| id       | string                 | **Optional**  | A stable identifier for the typer's character, as an opaque string |
| state    | [active\|paused\|done] | **Mandatory** | The current typing state of the typer.                       |
| since    | integer                | **Optional**  | When this stretch of typing started, in milliseconds since 1970-01-01 UTC. |
| scope    | string                 | **Optional**  | The scope in which the typing user is active. Usually passed on from the sending client, but can originate from server knowledge as well. |
| ttl      | integer                | **Optional**  | A hint for how many seconds to keep showing this entry without hearing about the same typer again.  See [ttl](#ttl). |

A user may appear multiple times in this list, but with different scopes - for example when typing for scope A paused and typing in scope B started.

#### since

``since`` marks one stretch of typing. It stays the same on every repeat, so a receiver can tell "still typing" from "started again" by comparing values, without comparing clocks. Showing how long someone has been typing does compare the typer's clock with the receiver's, so that figure is approximate.

``since`` does not fit in 32 bits. Read it as a 64-bit integer or a double.

The server keeps ``since`` as sent when it is a whole number no more than a few minutes after the server's clock and no more than an hour before it. Otherwise it uses the time the message arrived. Allowing a little future skew keeps the value the same across repeats from a client whose clock runs slightly fast.

#### ttl

A client stops showing a typer it has not heard about for a while, so that a typer whose stop message is lost does not stay shown. `ttl` is the server's hint for how long to wait.

Without `ttl`, a client waits `repeat` plus `idle` from `Settings`, plus 10 seconds. With the defaults that is 30 seconds. While someone types, the longest gap between messages about them is just under `repeat` plus `idle`, so anything shorter would make them flicker out mid-sentence. A server sends `ttl` only to ask for longer than that, and a client may cap it.

## Operation

### Server

* The server sends a `configure` command to every client that indicated support for this package. The configure command can be sent without parameters if the server is not interested in handling scopes or redefining timeouts.
* The server must track typing activity per user and scope.
* The server should ignore `state` events for unknown scopes.
* The server ignores `state` from a connection with no player logged in.
* A connection that closes, or that is not heard from for longer than a receiver would keep showing it (see [ttl](https://mudstandards.org/gmcp/client_typing/#ttl)), stops typing.
* The server should filter which clients receive `event` - a player that has muted all channels should not be bothered with events for the channel.
* When a player leaves a room (or other scope), the server sends `state: "done"` for them to the players in the room they left, and an empty list to the player who moved.
* The server limits how often it relays `state` from one connection, so a client that starts and stops in a loop cannot flood a room. About one change a second is enough.
* The server should send `event`s in a regular interval. (See "[Adjusting load](#Ad)"). It is recommended that the `ttl` parameter is set to match this interval.
* The server should filter events sent to a client based on its `configured` preferences when given or assume an unfiltered subscription otherwise.

### Client behavior

* On `state: active`, show the typer and reset their expiry to now plus `ttl` or otherwise default twice the `repeat` interval.
* On `state: paused` show the typer as pausing/sleeping and reset their expiry to now plus 4x`ttl` or otherwise default 8 times the `repeat` interval.
* On `state: done`, remove the entry.
* On an empty list, remove every entry for that scope.
* Drop every entry when the connection closes.
* Treat a malformed entry (no `id`, or `is` unreadable) as absent.
* Cap `ttl` (a few minutes is enough) and the number of entries kept, and remove control and bidirectional-override characters from `name` before showing it.
* The client should filter the `state` events sent to the server, based on an eventually existing `blocked` property in the `configure` command.

### Adjusting load

The default interval for clients to inform the server about the typing state is 10 seconds, but can be changed by the server.

A best practice decision is the interval in which the server sends updates to the clients. A interval of 1 second is recommended. During this time, the server collects received `state` events and updates the internal states. 

In heavy load conditions the server might increase both intervals. The client can be told to send less often by resending the `configure` command higher values. The `event.ttl` property can be used to tell clients when to expect the next update

#### Selectively muting `state` in a client

A server CAN decide to mute `state` events from a client for a specific scope, by resending the `configure` command where the scope is not listed in the `scope` property, but in the `blocked` property. 

#### Selectively muting `event` from a server

A client CAN decide to unsubscribe from `event`s for a specific scope, by resending the `configured` command with the remaining scopes it is interested in. 