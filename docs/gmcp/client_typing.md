---
sidebar_label: Client.Typing
---
# The ``Client.Typing`` package

**Source**: [SharpMUSH](https://github.com/SharpMUSH/SharpMUSH)

This is a proposal and request for comments only.

## Motivation

Many chat programs show "Wren is typing..." while someone writes a reply. Roleplay on a MUD has the same need, more so: a pose can take minutes to write, and the others waiting on it cannot tell whether someone is writing or has gone quiet.

This package lets a client say when its player starts and stops typing, and lets the server tell other clients who is typing in a given context. The room the player stands in is the default context, ``Client.Typing.Local``, and every server that takes part sends it. A server can add others, such as a channel, a scene or a group.

The server keeps no typing state. It relays what one client says to the clients that should hear it, using what it already knows about rooms and connections, and every entry it sends carries its own expiry, so a typer whose connection drops without a word disappears on their own.

## Messages

| Message                      | Direction        | Purpose |
| ---------------------------- | ---------------- | ------- |
| ``Client.Typing.Recommended`` | server to client | The server takes part, and how it suggests the client report |
| ``Client.Typing.State``       | client to server | The player started, is still, or stopped typing |
| ``Client.Typing.Local``       | server to client | Who in the player's room started or stopped typing. The default context |
| ``Client.Typing.<Context>``   | server to client | The same, for another context, such as ``Client.Typing.Channel`` |

``Recommended`` and ``State`` are reserved. Every other name under ``Client.Typing`` is a context. A server that takes part sends ``Local``; every other context is optional.

## Starting

1. A client that sends or shows typing adds the package to its supported list:

   ````
   Core.Supports.Add [ "Client.Typing 1" ]
   ````

2. A server that takes part answers with ``Client.Typing.Recommended``. A server sends ``Client.Typing.*`` messages only to clients that list this package.
3. The client sends ``Client.Typing.State`` only after it has received ``Client.Typing.Recommended`` on this connection. A server that never sends it is never told when the player types.

A client that listed the package and no longer shows typing, for example because the player turned it off mid-session, may send ``Core.Supports.Remove [ "Client.Typing" ]`` so the server stops sending it ``Client.Typing.*`` messages it would only discard. This changes only what the server sends: the client may still send ``Client.Typing.State``.

## Client.Typing.Recommended

Sent by the server once the client lists this package, and again whenever its recommendations change. Everything in it is a recommendation: a client may follow it, use its own rule, or use a command list it gets from another package.

### Example

````json
Client.Typing.Recommended {
  "prefixes": ["say ", "pose ", "\"", ":", ";"],
  "repeat": 10,
  "idle": 10
}
````

### Parameter

| Property | Type            | Required     | Description |
| -------- | --------------- | ------------ | ----------- |
| prefixes | array of string | **Optional** | Lines the server suggests counting as typing: those that start with one of these, compared without regard to case. Usually the commands others see, a subset of the game's commands. Absent or empty means the server makes no suggestion, not that nothing counts |
| repeat   | integer         | **Optional** | Seconds between repeats while the player goes on typing. 10 when absent |
| idle     | integer         | **Optional** | Seconds without a keystroke after which the client reports that typing stopped. 10 when absent. A game with long poses may suggest more |

A client ignores properties it does not know, so later versions can add recommendations.

## Client.Typing.State

Sent by the client when its player starts typing, again while typing goes on, and once more when typing stops.

### Example

Typing started, or is still going on:

````json
Client.Typing.State {
  "is": true,
  "since": 1764371000000
}
````

Typing stopped:

````json
Client.Typing.State {
  "is": false
}
````

### Parameter

| Property | Type    | Required      | Description |
| -------- | ------- | ------------- | ----------- |
| is       | boolean | **Mandatory** | ``true`` while the player is typing, ``false`` when they stopped |
| since    | integer | **Mandatory** with ``is: true`` | When this stretch of typing started, in milliseconds since 1970-01-01 UTC. The same value on every repeat until typing stops. Left out with ``is: false`` |
| channel  | string  | **Optional**  | The channel the line is going to, when the player is writing on one. See [Client.Typing.Channel](#example-clienttypingchannel) |

A server ignores properties it does not know.

### When to send

- ``is: true`` when a keystroke leaves text in the input line that counts as typing, and the player was not already typing.
- ``is: true`` again with the same ``since`` when a keystroke comes at least ``repeat`` seconds after the last message. The repeat keeps the indicator alive on other clients, and lets a player who arrives later see it. A client must not repeat less often than recommended, or others stop seeing the player before they stop typing.
- ``is: false`` when the line is sent, when the input is cleared or left blank, when the line stops counting as typing (for example, the player erased the command), when the player turns off sending, and after ``idle`` seconds with no keystroke.

A client does not send a message per keystroke, and never reports while its input is hidden, such as at a password prompt.

### Which lines count

That is up to the client. It may report every line, only lines starting with one of the server's ``prefixes``, or follow its own rule, and may let the player choose. Lines others will see, such as speech and poses, are the usual choice; commands like ``look`` or ``inventory`` are not.

## Client.Typing.Local

Sent by the server to tell a client who in its player's room started or stopped typing. The context is the room the receiving player is in.

This is the default context. Every server that takes part sends it, and a client that shows only one context shows this one.

### Example

````json
Client.Typing.Local [
  {
    "name": "Wren",
    "id": "#12:1764000000",
    "session": "3f9c0a1e7b2d4c55",
    "is": true,
    "since": 1764371000000,
    "ttl": 30,
    "room": "#1234"
  }
]
````

The payload is a list of changes: one entry for each connection that started or stopped, not everyone typing. One message can carry several entries, as when a player with two connections leaves the room.

An empty list means the receiving player's context changed: the client forgets everyone it had for that context. A server may send it, for example, to a player who just moved:

````json
Client.Typing.Local []
````

### Parameter

Each entry in the list:

| Property | Type    | Required      | Description |
| -------- | ------- | ------------- | ----------- |
| name     | string  | **Mandatory** | The typer's name as the receiving player would see it. UTF-8, no color codes |
| id       | string  | **Mandatory** | A stable identifier for the typer's character, as an opaque string |
| session  | string  | **Mandatory** | An opaque identifier for one connection of the typer. Stable for as long as that connection lasts. It must not reveal which connection it is (for example, a salted hash rather than a socket number) |
| is       | boolean | **Mandatory** | ``true`` if this connection is typing, ``false`` if it stopped |
| since    | integer | **Mandatory** with ``is: true`` | When this stretch of typing started, in milliseconds since 1970-01-01 UTC. Left out with ``is: false`` |
| ttl      | integer | **Mandatory** with ``is: true`` | How many seconds the receiving client keeps showing this entry without hearing about the same session again. Left out with ``is: false`` |
| room     | string  | **Mandatory** | The room the typer and the receiving player share, as an opaque string. See [room](#room) |

### room

``room`` names the room the entry belongs to, so a client can tell this room's typers from those of a room its player has left, even when messages cross a move.

Use the identifier the server already gives the room elsewhere, such as ``num`` in ``Room.Info`` (written as a string) or ``id`` in ``mudstd.room``, so a client can match the two. A server that keeps room numbers private, for example to discourage automapping, may send any value that stays the same for that room, such as a salted hash.

### What the server sends, and when

- When a client sends ``Client.Typing.State`` without ``channel``, the server sends one entry to every other connected player in the typer's room who should see it. It leaves out players who cannot see the typer (for example, because the typer is hidden), and players the typer could not speak to (for example, because of an ignore list). The typer is never told about themselves.
- When a player leaves a room, the server sends ``is: false`` for each of their connections to the players in the room they left. Their client's next repeat announces them in the new room.
- When a connection closes, the server sends ``is: false`` for it to the room.
- The server ignores ``Client.Typing.State`` from a connection with no player logged in.
- The server limits how often it relays ``Client.Typing.State`` from one connection, so a client that starts and stops in a loop cannot flood a room. About one change a second is plenty.

### since

``since`` marks one stretch of typing. Because it stays the same on every repeat, a receiver can tell "still typing" from "started again" by comparing values, with no clocks involved. Showing how long someone has been typing compares the typer's clock with the receiver's, so that figure is approximate.

``since`` does not fit in 32 bits: read it as a 64-bit integer or a double.

The server passes ``since`` on unchanged when it is a whole number no more than a few minutes after the server's clock and no more than an hour before it. Otherwise it uses the time the message arrived. Allowing a little future skew keeps the value the same across repeats from a client whose clock runs slightly fast.

### ttl

``ttl`` must be longer than ``repeat`` plus ``idle``. While someone types, the longest gap between their messages is just under that sum, so a shorter ``ttl`` would make them flicker out mid-sentence. With the default 10 and 10, 30 is a reasonable ``ttl``.

## Other contexts

``Client.Typing.Local`` is the default context. A server can tell clients about typing in other places a player writes, by sending the same entries under another name:

````
Client.Typing.<Context>
````

The server decides which contexts a message reaches, from what it knows about the typer, and sends one message per context. Every context shares the fields ``name``, ``id``, ``session``, ``is``, ``since`` and ``ttl``, and adds one naming which one it is, as ``Local`` does with ``room``.

A client keeps a separate list of typers for each context it understands, and ignores contexts it does not.

### Example: Client.Typing.Channel

A channel is heard by its listeners wherever they stand, so typing on one belongs to the channel, not the room. The server cannot tell from ``Client.Typing.State`` alone that a line is going to a channel, so here the client says so, with ``channel``.

This context is meant to be used alongside the ``Comm.Channel`` package from Iron Realms, which most clients already read. ``Comm.Channel.List`` gives each channel a ``name`` and the ``command`` that talks on it, so a client can tell from the input line which channel it is going to, and the same ``name`` comes back in ``Comm.Channel.Text``.

The client sends the channel's ``name`` in ``Client.Typing.State``:

````json
Client.Typing.State {
  "is": true,
  "since": 1764371000000,
  "channel": "newbie"
}
````

The server sends ``Client.Typing.Channel`` to the channel's other listeners, and to no other context: the room and the scene do not see a line going to a channel. Each entry adds the channel's name:

````json
Client.Typing.Channel [
  {
    "name": "Wren",
    "id": "#12:1764000000",
    "session": "3f9c0a1e7b2d4c55",
    "is": true,
    "since": 1764371000000,
    "ttl": 30,
    "channel": "newbie"
  }
]
````

| Property | Type   | Required      | Description |
| -------- | ------ | ------------- | ----------- |
| channel  | string | **Mandatory** | The channel's ``name``, as ``Comm.Channel.List`` gives it. A client uses it to show the typer beside that channel and to drop entries for a channel its player has left |

Rules for ``channel`` in ``Client.Typing.State``:

- The client sends it only for a channel named in the latest ``Comm.Channel.List`` on this connection. A server that does not send ``Comm.Channel.List`` is never told about channel typing.
- ``is: false`` carries the same ``channel`` as the ``is: true`` it ends, so the server, which keeps no typing state, knows which context to tell.
- When the line moves to another channel, or off a channel, the client ends the old stretch with ``is: false`` and starts a new one with a new ``since``.
- The server ignores a ``channel`` its player cannot speak on, and sends nothing for that message.
- Tells go to one person, and ``Comm.Channel.List`` does not list them, so this context does not cover them.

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

The same ``Client.Typing.State`` message from one client can produce both a ``Client.Typing.Local`` entry for the room and a ``Client.Typing.CurrentScene`` entry for the scene. A client showing both should show each typer once.

### Naming further contexts

A server adding a context should:

- Name it for where the receiving player sees the typing, in the same style: ``Client.Typing.Group`` for a party. Never ``Recommended`` or ``State``.
- Add a field naming which one (a channel name, a group id), so a client with several open can sort the entries.
- Keep the shared fields (``name``, ``id``, ``session``, ``is``, ``since``, ``ttl``) unchanged, so one client parser reads every context.

## Booleans

Send ``is`` as JSON ``true`` or ``false``. On reading, also accept ``1`` and ``0``, and the strings ``"true"`` and ``"false"``, as some MUD drivers write them. Anything else is unreadable, and an absent value is never read as ``false``.

## Client behaviour

- Key entries by context, ``id`` and ``session``. A player shows as typing while any of their sessions in that context has ``is: true`` and has not passed its ``ttl``. This shows a player with two connections once, and keeps them shown until both have stopped.
- On ``is: false`` for a session, remove that session's entry.
- On each entry with ``is: true``, reset that session's expiry to now plus ``ttl``.
- On an empty list, remove every entry for that context.
- Drop every ``Client.Typing.Channel`` entry for a channel that leaves ``Comm.Channel.List``.
- On a ``Client.Typing.Local`` entry whose ``room`` differs from the entries held, drop the held entries first: the player has moved, and the old room no longer reports to them. A client that also reads a room package drops them as soon as that package reports the move.
- Drop every entry when the connection closes.
- Treat a malformed entry (no ``session``, no ``id``, or ``is`` unreadable) as absent.
- Cap ``ttl`` (a few minutes is plenty) and the number of entries kept, and remove control and bidirectional-override characters from ``name`` before showing it.

### Showing it

- Keep the indicator apart from the game's text, so it never mixes into a log or a trigger.
- Do not rely on colour alone, and keep any animation subtle for players who ask for reduced motion.
- For screen readers, announce a typer once when they start, not on every repeat, and let the player turn announcements off.

## Privacy

- ``session`` stands for a connection without naming it. A server should derive it from a secret it does not share, so the value cannot be traced back to a socket or address. It does show that a player has more than one connection.
- Whether to send typing, and whether to show it, is the client's choice. It opts in by implementing the package, and may give the player a setting for each.
- A server must not tell a player about a typer they could not otherwise see. A typer who becomes hidden mid-sentence may stay shown to others until their ``ttl`` runs out.
