---
sidebar_label: Client.Typing
---
# The ``Client.Typing`` package

**Source**: [SharpMUSH](https://github.com/SharpMUSH/SharpMUSH)

This is a proposal and request for comments only.

## Motivation

Many chat programs show "Wren is typing..." while someone writes a reply. Roleplay on a MUD has the same need, more so: a pose can take minutes to write, and the others waiting on it cannot tell whether someone is writing or has gone quiet.

This package lets a client say when its player starts and stops typing, and lets the server tell other clients who is typing, scope by scope. The room the player stands in is the default scope, ``Client.Typing.Local``. A server can add others, such as a channel, a scene or the whole game.

## Simple and advanced implementations

A simple implementation shows who is typing in the room. An advanced one adds the rest. Everything in the advanced set has a default for when the other side does not send it, so a simple client works with an advanced server, and the other way round.

### Simple

| Message                          | Direction        | What a simple implementation does |
| -------------------------------- | ---------------- | --------------------------------- |
| ``Client.Typing.Settings``       | server to client | The server sends it, even as ``{}``. The client waits for it before reporting |
| ``Client.Typing.Local.Prefixes`` | server to client | Optional for the server. The client may use it or its own rule |
| ``Client.Typing.Local.State``    | client to server | The client reports typing in the room |
| ``Client.Typing.Local.Event``    | server to client | The server tells the room; the client shows it |

A simple client lists ``Client.Typing 1`` and ``Client.Typing.Local 1``.

### Advanced

| Feature | Messages | When the other side is simple |
| ------- | -------- | ----------------------------- |
| The server stops and starts listening | ``listen`` in ``Client.Typing.Settings`` | A simple server never sends it, and absent means ``true`` |
| The client stops and starts hearing a scope | ``Client.Typing.<Scope>.Listen`` | A simple client never sends it, and a client that never sends it is listening. A simple server ignores it, and the client does not show what arrives |
| Channels | ``Client.Typing.Channel.Prefixes``, ``.State``, ``.Event`` | A simple client does not list ``Client.Typing.Channel``, so it gets none of them; a channel line it counts as typing is reported to the room, which is one reason to count only the server's ``Local.Prefixes``. A simple server sends no ``Prefixes``, so an advanced client never reports a channel |
| The whole game | ``Client.Typing.Global.Event`` | Sent only to clients that list ``Client.Typing.Global``, and only by a game that turns it on |
| Further scopes | ``Client.Typing.<Scope>.Event``, such as ``CurrentScene`` | Sent only to clients that list the scope |

## Messages

The package is ``Client.Typing``. Each scope is a subpackage.

| Message                            | Direction        | Purpose |
| ---------------------------------- | ---------------- | ------- |
| ``Client.Typing.Settings``         | server to client | The server takes part, whether it is listening, and how often the client should report |
| ``Client.Typing.<Scope>.Prefixes`` | server to client | Lines the server suggests reporting into that scope |
| ``Client.Typing.<Scope>.State``    | client to server | The player started, is still, or stopped typing a line going to that scope |
| ``Client.Typing.<Scope>.Listen``   | client to server | Whether the client wants that scope's events |
| ``Client.Typing.<Scope>.Event``    | server to client | Who started or stopped typing in that scope |

``Settings`` belongs to the package. Every other subpackage is a scope. A scope the client types into (``Local``, ``Channel``) has ``Prefixes`` and ``State``. A scope the server works out for itself (``Global``, ``CurrentScene``) has only ``Event`` and ``Listen``.

## Starting

1. A client lists the package and each scope it supports:

   ````
   Core.Supports.Add [ "Client.Typing 1", "Client.Typing.Local 1", "Client.Typing.Channel 1" ]
   ````

2. A server that takes part answers ``Client.Typing 1`` with ``Client.Typing.Settings``, and each scope it supports with that scope's ``Prefixes``, if it has one.
3. The client sends a ``State`` only after it has received ``Client.Typing.Settings`` on this connection, and only while the latest one is listening. A server that never sends it is never told when the player types.
4. The server sends a scope's messages only to clients that list that scope. Listing ``Client.Typing`` alone turns on no scope.

Listing a scope says the client supports it, not that the player wants to see it. Each side says what it wants with a message of its own: the server with ``listen`` in ``Client.Typing.Settings``, the client with ``Client.Typing.<Scope>.Listen``. Both can change their minds at any time during the session.

## Client.Typing.Settings

Sent by the server once the client lists ``Client.Typing``, and again whenever the settings change.

### Example

````json
Client.Typing.Settings {
  "listen": true,
  "repeat": 10,
  "idle": 10
}
````

### Parameter

| Property | Type    | Required     | Description |
| -------- | ------- | ------------ | ----------- |
| listen   | boolean | **Optional** | Whether the server wants ``State`` now. ``true`` when absent |
| repeat   | integer | **Optional** | Seconds between repeats while the player goes on typing. 10 when absent |
| idle     | integer | **Optional** | Seconds without a keystroke after which the client reports that typing stopped. 10 when absent. A game with long poses may ask for more |

A server that takes part sends ``Settings`` even when it has nothing to change from the defaults, as ``Client.Typing.Settings {}``.

A later ``Settings`` replaces the earlier one. With ``listen: false``, the client stops sending ``State`` until a ``Settings`` with ``listen: true`` (or without ``listen``) arrives; it need not send a final ``is: false``, since the server has stopped listening. When the server listens again, a client whose player is typing reports it as a new stretch.

A client ignores properties it does not know, so later versions can add settings.

## Reporting typing

The client reports into the scope the line is going to: a line that matches a channel's prefixes goes to ``Client.Typing.Channel.State``, and any other line that counts as typing goes to ``Client.Typing.Local.State``. Each scope's ``State`` carries ``is`` and ``since``, and whatever that scope adds.

### Example

Typing started, or is still going on:

````json
Client.Typing.Local.State {
  "is": true,
  "since": 1764371000000
}
````

Typing stopped:

````json
Client.Typing.Local.State {
  "is": false
}
````

### Parameter

| Property | Type    | Required      | Description |
| -------- | ------- | ------------- | ----------- |
| is       | boolean | **Mandatory** | ``true`` while the player is typing, ``false`` when they stopped |
| since    | integer | **Mandatory** with ``is: true`` | When this stretch of typing started, in milliseconds since 1970-01-01 UTC. The same value on every repeat until typing stops. Left out with ``is: false`` |

A server ignores properties it does not know.

### When to send

- ``is: true`` when a keystroke leaves text in the input line that counts as typing, and the player was not already typing.
- ``is: true`` again with the same ``since`` when a keystroke comes at least ``repeat`` seconds after the last message. The repeat keeps the indicator alive on other clients, and lets a player who arrives later see it. A client must not repeat less often than asked, or others stop seeing the player before they stop typing.
- ``is: true`` with a new ``since`` in the new scope when the line moves to another scope, such as onto or off a channel. A connection types one line at a time, so a ``State`` in one scope ends that connection's typing in any other; the client need not send ``is: false`` to the old one.
- ``is: false`` when the line is sent, when the input is cleared or left blank, when the line stops counting as typing (for example, the player erased the command), when the player turns off sending, and after ``idle`` seconds with no keystroke.

A client does not send a message per keystroke, and never reports while its input is hidden, such as at a password prompt.

### Which lines count

That is up to the client. It may report every line, only lines starting with one of the server's prefixes, or follow its own rule, and may let the player choose. Lines others will see, such as speech and poses, are the usual choice; commands like ``look`` or ``inventory`` are not.

## What the server does

The server tracks, for each connection, the scope it is typing in, its ``since``, and anything the scope adds, such as the channel. It reports each player once per scope, however many connections they have:

- A player is typing in a scope while any of their connections is typing in it.
- The server sends ``is: true`` when the first of a player's connections starts, and again on each repeat from any of them. ``since`` is the earliest among the connections typing in that scope.
- The server sends ``is: false`` when the last of them stops.
- A connection that closes, or that is not heard from for ``ttl`` seconds, stops typing.
- When the server sends ``listen: false``, every connection it sent that to stops typing, and the server sends ``is: false`` for the players that leaves with none.
- The server works out the scopes the client does not type into: ``Global`` from typing in any scope, ``CurrentScene`` from typing in the room.
- The server leaves out players who cannot see the typer (for example, because the typer is hidden), and players the typer could not speak to (for example, because of an ignore list). The typer is never told about themselves.
- The server ignores ``State`` from a connection with no player logged in.
- The server limits how often it relays ``State`` from one connection, so a client that starts and stops in a loop cannot flood a scope. About one change a second is plenty.

### since

``since`` marks one stretch of typing. Because it stays the same on every repeat, a receiver can tell "still typing" from "started again" by comparing values, with no clocks involved. Showing how long someone has been typing compares the typer's clock with the receiver's, so that figure is approximate.

``since`` does not fit in 32 bits: read it as a 64-bit integer or a double.

The server keeps ``since`` as sent when it is a whole number no more than a few minutes after the server's clock and no more than an hour before it. Otherwise it uses the time the message arrived. Allowing a little future skew keeps the value the same across repeats from a client whose clock runs slightly fast.

### ttl

``ttl`` must be longer than ``repeat`` plus ``idle``. While someone types, the longest gap between their messages is just under that sum, so a shorter ``ttl`` would make them flicker out mid-sentence. With the default 10 and 10, 30 is a reasonable ``ttl``.

## Events

Every scope's ``Event`` carries a list of changes: one entry for each player who started, is still, or stopped typing in that scope, not everyone typing. One message can carry several entries, as when several players leave a room together.

An empty list means the receiving player's scope changed: the client forgets everyone it had for that scope. A server may send it, for example, to a player who just moved:

````json
Client.Typing.Local.Event []
````

### Entry

Every scope shares these fields:

| Property | Type    | Required      | Description |
| -------- | ------- | ------------- | ----------- |
| name     | string  | **Mandatory** | The typer's name as the receiving player would see it. UTF-8, no color codes |
| id       | string  | **Mandatory** | A stable identifier for the typer's character, as an opaque string |
| is       | boolean | **Mandatory** | ``true`` if the typer is typing, ``false`` if they stopped |
| since    | integer | **Mandatory** with ``is: true`` | When this stretch of typing started, in milliseconds since 1970-01-01 UTC. Left out with ``is: false`` |
| ttl      | integer | **Mandatory** with ``is: true`` | How many seconds the receiving client keeps showing this entry without hearing about the same typer again. Left out with ``is: false`` |

A scope may add a field naming which one it is, such as a room or a channel.

### Listen

Advanced. A client tells the server whether it wants a scope's events with that scope's ``Listen``, for example because its player turned off seeing who types on channels:

````json
Client.Typing.Channel.Listen false
````

- The body is a boolean. A client that lists a scope and never sends ``Listen`` is listening.
- With ``false``, the server stops sending that scope's ``Event`` to this connection. It goes on sending the scope's ``Prefixes``, so the client can still report its own typing there.
- With ``true``, the server sends that scope's ``Event`` again. It may follow with an entry for each player typing in that scope now, so the client does not wait for their next repeat.
- ``Listen`` is about what this connection hears. It changes nothing about whether the player's own typing is reported, which is up to the client sending ``State``.
- It lasts for the connection. A client that reconnects sends it again.

## Client.Typing.Local

The room the receiving player is in. This is the default scope: every server that takes part supports it, and a client that shows only one scope shows this one.

### Client.Typing.Local.Prefixes

Sent by the server once the client lists ``Client.Typing.Local``, and again whenever the list changes. It names the commands the server suggests counting as typing in the room: lines that start with one of them, compared without regard to case. Usually the commands others see, a subset of the game's commands. An empty list means the server makes no suggestion, not that nothing counts.

````json
Client.Typing.Local.Prefixes ["say ", "pose ", "\"", ":", ";"]
````

### Client.Typing.Local.State

The client's report for a line going to the room. It carries ``is`` and ``since`` only.

### Client.Typing.Local.Event

Sent to the players in the typer's room when the typer's state changes.

````json
Client.Typing.Local.Event [
  {
    "name": "Wren",
    "id": "#12:1764000000",
    "is": true,
    "since": 1764371000000,
    "ttl": 30,
    "room": "#1234"
  }
]
````

| Property | Type   | Required     | Description |
| -------- | ------ | ------------ | ----------- |
| room     | string | **Optional** | The room, as an opaque string |

``room`` lets a client tell this room's typers from those of a room its player has left, even when messages cross a move. When sent, it is the identifier the server already gives the room elsewhere, such as ``num`` in ``Room.Info`` (written as a string) or ``id`` in ``mudstd.room``, so a client can match the two. A server that keeps room numbers private, for example to discourage automapping, leaves it out or sends any value that stays the same for that room, such as a salted hash.

When a player leaves a room, the server sends ``is: false`` for them to the players in the room they left, and ``Client.Typing.Local.Event []`` to the player who moved.

## Client.Typing.Channel

Advanced. Channels the receiving player listens to. A channel is heard wherever its listeners stand, so typing on one belongs to the channel, not the room.

### Client.Typing.Channel.Prefixes

Sent by the server once the client lists ``Client.Typing.Channel``, and again whenever the player's channels change. One item per channel the player can speak on, with the commands and aliases that talk on it, compared without regard to case. An empty list means the player has no channels.

````json
Client.Typing.Channel.Prefixes [
  { "channel": "newbie", "prefixes": ["newbie ", "nb ", "+newbie "] },
  { "channel": "ooc", "prefixes": ["ooc ", "+ooc "] }
]
````

| Property | Type            | Required      | Description |
| -------- | --------------- | ------------- | ----------- |
| channel  | string          | **Mandatory** | The channel's name, as ``Client.Typing.Channel.State`` and ``Client.Typing.Channel.Event`` give it |
| prefixes | array of string | **Mandatory** | Lines that start with one of these go to this channel |

### Client.Typing.Channel.State

The client's report for a line going to a channel. It adds the channel:

````json
Client.Typing.Channel.State {
  "is": true,
  "since": 1764371000000,
  "channel": "newbie"
}
````

| Property | Type   | Required      | Description |
| -------- | ------ | ------------- | ----------- |
| channel  | string | **Mandatory** with ``is: true`` | The channel, as named in the latest ``Client.Typing.Channel.Prefixes``. Left out with ``is: false`` |

A client reports a channel only if it is in the latest list, so a server that sends no list is never told about channel typing. The server ignores a channel the player cannot speak on, and sends nothing for that message.

### Client.Typing.Channel.Event

Sent to the channel's other listeners when the typer's state on that channel changes. A line going to a channel reaches no other scope: the room does not see it.

````json
Client.Typing.Channel.Event [
  {
    "name": "Wren",
    "id": "#12:1764000000",
    "is": true,
    "since": 1764371000000,
    "ttl": 30,
    "channel": "newbie"
  }
]
````

| Property | Type   | Required      | Description |
| -------- | ------ | ------------- | ----------- |
| channel  | string | **Mandatory** | The channel, as named in ``Client.Typing.Channel.Prefixes`` |

Tells go to one person and are not channels, so this scope does not cover them.

## Client.Typing.Global

Advanced. Everyone in the game. ``Client.Typing.Global.Event`` tells a client who is typing anywhere, in any scope, for example to mark them in a player list.

It is off unless the game turns it on. On a busy game it sends every typing change to every client that lists it, and it tells players about typing in places they are not.

### Client.Typing.Global.Event

Sent, when the game has turned the scope on, to every connected player who lists ``Client.Typing.Global`` and could see the typer, for example on a ``WHO`` list. It carries only the shared fields.

````json
Client.Typing.Global.Event [
  {
    "name": "Wren",
    "id": "#12:1764000000",
    "is": true,
    "since": 1764371000000,
    "ttl": 30
  }
]
````

## Further scopes

Advanced. A server can add a scope for any other place a player writes, as a subpackage. A scope the client types into has ``Prefixes``, ``State``, ``Event`` and ``Listen``; a scope the server works out for itself has ``Event`` and ``Listen``.

A server adding a scope should:

- Name it for where the receiving player sees the typing, in the same style. Never ``Settings``.
- Add a field naming which one (a scene id, a group id), so a client with several open can sort the entries.
- Keep the shared fields unchanged, so one client parser reads every scope.

### Example: Client.Typing.CurrentScene

A scene is a roleplay session that can span rooms. A server sends ``Client.Typing.CurrentScene.Event`` to the players taking part in the scene the typer is currently writing in, wherever they stand. The server knows which scene that is from the typer's room typing, so the scope has no ``Prefixes`` or ``State``.

````json
Client.Typing.CurrentScene.Event [
  {
    "name": "Wren",
    "id": "#12:1764000000",
    "is": true,
    "since": 1764371000000,
    "ttl": 30,
    "scene": "42"
  }
]
````

| Property | Type   | Required      | Description |
| -------- | ------ | ------------- | ----------- |
| scene    | string | **Mandatory** | The scene the typer is writing in. A client uses it to drop entries for a scene its player has since left |

The same ``Client.Typing.Local.State`` can produce both a ``Client.Typing.Local.Event`` entry for the room and a ``Client.Typing.CurrentScene.Event`` entry for the scene. A client showing both should show each typer once.

## Booleans

Send ``is``, ``listen`` and the body of ``Listen`` as JSON ``true`` or ``false``. On reading, also accept ``1`` and ``0``, and the strings ``"true"`` and ``"false"``, as some MUD drivers write them. Anything else is unreadable, and an absent value is never read as ``false``.

## Client behaviour

- Key entries by scope, ``id``, and the scope's own field (``room``, ``channel``, ``scene``) when there is one.
- On ``is: true``, show the typer and reset their expiry to now plus ``ttl``.
- On ``is: false``, remove the entry.
- On an empty list, remove every entry for that scope.
- On a ``Client.Typing.Local.Event`` entry whose ``room`` differs from the entries held, drop the held entries first: the player has moved. A client that also reads a room package drops them as soon as that package reports the move.
- Drop ``Client.Typing.Channel.Event`` entries for a channel that leaves ``Client.Typing.Channel.Prefixes``.
- Drop every entry when the connection closes.
- Treat a malformed entry (no ``id``, or ``is`` unreadable) as absent.
- Cap ``ttl`` (a few minutes is plenty) and the number of entries kept, and remove control and bidirectional-override characters from ``name`` before showing it.

### Showing it

- Keep the indicator apart from the game's text, so it never mixes into a log or a trigger.
- Do not rely on colour alone, and keep any animation subtle for players who ask for reduced motion.
- For screen readers, announce a typer once when they start, not on every repeat, and let the player turn announcements off.

## Privacy

- An entry describes a player, not a connection: nothing in it shows how many connections a player has.
- Whether to send typing, and whether to hear it, is the client's choice. A client that supports the package may give the player a setting for each, and acts on it by not sending ``State``, and by sending ``Listen false`` for the scopes the player does not want to hear.
- A server keeps a client's ``Listen`` to itself: it does not tell other players who has turned typing off.
- A server must not tell a player about a typer they could not otherwise see. A typer who becomes hidden mid-sentence may stay shown to others until their ``ttl`` runs out.
