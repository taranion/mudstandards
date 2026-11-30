---
sidebar_label: Client.Typing
---
# The ``Client.Typing`` package

**Source**: [SharpMUSH](https://github.com/SharpMUSH/SharpMUSH)

This is a proposal and request for comments only.

## Motivation

Many chat programs show "Wren is typing..." while someone writes a reply. Roleplay on a MUD has the same need, more so: a pose can take minutes to write, and the others waiting on it cannot tell whether someone is writing or has gone quiet.

This package lets a client say when its player starts and stops typing, and lets the server tell other clients who is typing in a given context. The room the player stands in is one context (``Client.Typing.Local``). A server can define others, such as a scene, a channel or a group, without changing the client's side of the protocol.

The server keeps no state. It relays what one client says to the clients that should hear it, and every entry it sends carries its own expiry, so a typer whose connection drops without a word disappears on their own.

## Support

A client that sends or shows typing adds the package to its supported list:

````
Core.Supports.Add [ "Client.Typing 1" ]
````

A server sends ``Client.Typing.*`` messages only to clients that list this package.

## Client.Typing

Sent by the client when its player starts typing, again every 10 seconds while typing goes on, and once more when typing stops.

### Example

Typing started, or is still going on:

````json
Client.Typing {
  "is": true,
  "since": 1764371000000
}
````

Typing stopped:

````json
Client.Typing {
  "is": false
}
````

### Parameter

| Property | Type    | Required      | Description |
| -------- | ------- | ------------- | ----------- |
| is       | boolean | **Mandatory** | ``true`` while the player is typing, ``false`` when they stopped |
| since    | integer | **Mandatory** with ``is: true`` | When typing started, in milliseconds since 1970-01-01 UTC. The same value on every repeat until typing stops, so a receiver can debounce on it. Left out with ``is: false`` |

### When to send

- ``is: true`` when a keystroke leaves text in the input line and the player was not already typing.
- ``is: true`` again every 10 seconds while the player goes on typing, with the same ``since``. The repeat is what keeps the indicator alive on other clients, and what lets a player who arrives later see it.
- ``is: false`` when the line is sent, when the input is cleared or left blank, and after about 10 seconds with no keystroke.

A client should not send a message per keystroke.

Which lines count as typing is up to the client. A client may report every line, or only lines that will be seen by others, such as those starting with a speech or pose command (``say``, ``pose``, ``emote``, ``"``, ``:``), and leave out commands like ``look`` or ``inventory``. A client may let the player choose. If a line it reported stops qualifying, for example because the player erased the command, the client sends ``is: false``.

## Client.Typing.Local

Sent by the server to tell a client who in its player's room started or stopped typing. The context is the room the receiving player is in.

### Example

````json
Client.Typing.Local [
  {
    "name": "Wren",
    "id": "#12:1764000000",
    "session": "3f9c0a1e7b2d4c55",
    "is": true,
    "since": 1764371000000,
    "ttl": 30
  }
]
````

The payload is a list, so one message can carry several entries. A server uses this when one event stops several connections at once, such as a player with two connections leaving the room.

### Parameter

Each entry in the list:

| Property | Type    | Required      | Description |
| -------- | ------- | ------------- | ----------- |
| name     | string  | **Mandatory** | The typer's display name. UTF-8, no color codes |
| id       | string  | **Mandatory** | A stable identifier for the typer's character, as an opaque string |
| session  | string  | **Mandatory** | An opaque identifier for one connection of the typer. Stable for as long as that connection lasts. It must not reveal which connection it is (for example, a salted hash rather than a socket number) |
| is       | boolean | **Mandatory** | ``true`` if this connection is typing, ``false`` if it stopped |
| since    | integer | **Mandatory** with ``is: true`` | When typing started, in milliseconds since 1970-01-01 UTC. The same value across one stretch of typing, so a client can debounce on it. Left out with ``is: false`` |
| ttl      | integer | **Optional**  | How many seconds the receiving client keeps showing this entry without hearing about the same session again. Present when ``is`` is ``true``. A client that receives none uses 30 |

### What the server sends, and when

- When a client sends ``Client.Typing``, the server sends one entry to every other connected player in the typer's room who should see it. The server decides who that is: it may leave out players who cannot see the typer (for example, because the typer is hidden), and players who asked not to be told. The typer is never told about themselves.
- When a player leaves a room, the server sends ``is: false`` for each of their connections to the players in the room they left. Their client's next repeat announces them in the new room.
- When a connection closes, the server sends ``is: false`` for it to the room.
- The server should check ``since``: if it is later than the server's clock, or more than an hour earlier, use the time the message arrived instead.
- ``ttl`` should be comfortably longer than the client's 10 second repeat. 30 is a reasonable default.
- A player who asks not to share their typing has their ``is: true`` messages dropped. Their ``is: false`` messages still pass, so nothing is left showing when they turn sharing off mid-sentence.

## Other contexts

``Client.Typing.Local`` is one context. A server can tell clients about typing in other places a player writes, by sending the same entries under another name:

````
Client.Typing.<Context>
````

The client's side does not change: it sends ``Client.Typing`` as before. The server decides which contexts a message reaches, from what it knows about the typer, and sends one message per context. Each context adds whatever field a client needs to tell it apart from another of the same kind, alongside the fields above.

A client keeps a separate list of typers for each context it understands, and ignores contexts it does not.

### Example: Client.Typing.CurrentScene

A scene is a roleplay session that can span rooms. A server sends ``Client.Typing.CurrentScene`` to the players taking part in the scene the typer is currently writing in, wherever they stand. Each entry adds the scene's identifier:

````json
Client.Typing.CurrentScene [
  {
    "name": "Wren",
    "id": "#12:1764000000",
    "session": "3f9c0a1e7b2d4c55",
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

The same ``Client.Typing`` message from one client can produce both a ``Client.Typing.Local`` entry for the room and a ``Client.Typing.CurrentScene`` entry for the scene. A client showing both should show each typer once.

### Naming further contexts

A server adding a context should:

- Name it for where the receiving player sees the typing, in the same style: ``Client.Typing.Channel`` for a channel, ``Client.Typing.Group`` for a party.
- Add a field naming which one (a channel name, a group id), so a client with several open can sort the entries.
- Keep the entry fields above unchanged, so one client parser reads every context.

## Client behaviour

- Key entries by context and ``session``. A player shows as typing while any of their sessions in that context has ``is: true`` and has not passed its ``ttl``. This shows a player with two connections once, and keeps them shown until both have stopped.
- On ``is: false`` for a session, remove that session's entry.
- On each entry with ``is: true``, reset that session's expiry to now plus ``ttl``.
- Drop every ``Client.Typing.Local`` entry when the player changes rooms, since the old room no longer reports to them.
- Drop every entry when the connection closes.
- Treat a malformed entry (no ``session`` or no ``id``) as absent.

## Privacy

- ``session`` stands for a connection without naming it. A server should derive it from a secret it does not share, so the value cannot be traced back to a socket or address.
- Players should be able to turn off sharing their own typing, and turn off seeing others'.
- A server must not tell a player about a typer they could not otherwise see.
