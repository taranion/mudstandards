---
sidebar_label: Client.Typing (Variant A)
---
# The ``Client.Typing`` package (A)

**Source**: Mercutio @ [SharpMUSH](https://github.com/SharpMUSH/SharpMUSH)

This is a proposal and request for comments only.
Discuss on "Multi User Dungeon" Discord or on [Github Discussions](https://github.com/taranion/mudstandards/discussions/13)

## Motivation

Many chat programs show "Wren is typing..." while someone writes a reply. Roleplay on a MUD needs it more. A pose can take minutes to write, and the players waiting for it cannot tell whether someone is writing or has gone quiet.

With this package a client tells the server when its player starts and stops typing, and the server tells other clients who is typing. Each place a player can type to is a scope. The room is the default scope, ``Client.Typing.Local``. A server can add others, such as channels, a scene or the whole game.

The [simple implementation](#simple-implementation) covers typing in the room, and is enough to take part. The [advanced implementation](#advanced-implementation) adds the other scopes and ``Listen``. Each advanced feature has a default for when the other side does not use it, so simple and advanced implementations work together.

## Names

GMCP names a message ``<package>.<subpackage>.<command>``, and the subpackage can be left out, as in ``Core.Ping``. Here:

| Part       | Example         | What it is |
| ---------- | --------------- | ---------- |
| Package    | ``Client.Typing`` | This package. The client lists it in ``Core.Supports`` with a version |
| Subpackage | ``Local``       | A scope, such as ``Local`` or ``Channel``. The client lists each scope in ``Core.Supports`` |
| Command    | ``Event``       | What the message does: ``Settings`` on the package itself, and ``Prefixes``, ``State``, ``Event``, and in the advanced implementation ``Pattern`` and ``Listen``, on a scope |

So ``Client.Typing.Local.Event`` is package ``Client.Typing``, subpackage ``Local``, command ``Event``. ``Client.Typing.Settings`` has no subpackage: it is package ``Client.Typing``, command ``Settings``.

## Simple implementation

### Messages

| Message                          | Direction        | Purpose |
| -------------------------------- | ---------------- | ------- |
| ``Client.Typing.Settings``       | server to client | The server takes part, and how often the client should report |
| ``Client.Typing.Local.Prefixes`` | server to client | Commands that count as typing in the room. Without it, every line counts |
| ``Client.Typing.Local.State``    | client to server | The player started, is still, or stopped typing a line going to the room |
| ``Client.Typing.Local.Event``    | server to client | Who in the player's room started or stopped typing |

``Settings`` is a command of the package itself, with no subpackage, and is reserved (see [Reserved names](#reserved-names)). ``Local`` is the scope for the room the receiving player is in. Every server that takes part supports it.

### Starting

1. A client lists the package and the scope:

   ````
   Core.Supports.Add [ "Client.Typing 1", "Client.Typing.Local 1" ]
   ````

2. A server that takes part answers ``Client.Typing 1`` with ``Client.Typing.Settings``, and ``Client.Typing.Local 1`` with ``Client.Typing.Local.Prefixes``, if it wants only some lines reported.
3. The client sends ``Client.Typing.Local.State`` only after it has received ``Client.Typing.Settings`` on this connection. A server that does not want typing does not support the package, never sends ``Settings``, and is never told when the player types.
4. The server sends a scope's messages only to clients that list that scope. Listing ``Client.Typing`` alone turns on no scope.

Listing a scope means the client supports it. Whether the player wants to see it is up to the client.

### Client.Typing.Settings

Sent by the server once the client lists ``Client.Typing``, and again whenever the settings change. A later ``Settings`` replaces the earlier one.

````json
Client.Typing.Settings {
  "repeat": 10,
  "idle": 10
}
````

| Property | Type    | Required     | Description |
| -------- | ------- | ------------ | ----------- |
| version  | integer | **Optional** | The highest version of the package the server supports: ``2`` for the [advanced implementation](#advanced-implementation). 1 when absent |
| repeat   | integer | **Optional** | Seconds between repeats while the player goes on typing. 10 when absent |
| idle     | integer | **Optional** | Seconds without a keystroke after which the client reports that typing stopped. 10 when absent. A game with long poses may ask for more |

A server that takes part sends ``Settings`` even when it has nothing to change from the defaults, as ``Client.Typing.Settings {}``. A client ignores properties it does not know, so later versions can add settings.

### Client.Typing.Local.Prefixes

Sent by the server once the client lists ``Client.Typing.Local``, and again whenever the list changes. It lists the commands that count as typing in the room, usually the ones other players see, such as ``say`` and ``pose``. A line counts if it starts with one of them, ignoring case. An empty list, or no list, means the server wants to hear about any line. See [Which lines count](#which-lines-count).

````json
Client.Typing.Local.Prefixes ["say ", "pose ", "\"", ":", ";"]
````

### Client.Typing.Local.State

Sent by the client when its player starts typing a line going to the room, again while typing goes on, and once more when typing stops.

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

| Property | Type    | Required      | Description |
| -------- | ------- | ------------- | ----------- |
| is       | boolean | **Mandatory** | ``true`` while the player is typing, ``false`` when they stopped |
| since    | integer | **Mandatory** with ``is: true`` | When this stretch of typing started, in milliseconds since 1970-01-01 UTC. The same value on every repeat until typing stops. Left out with ``is: false`` |

A server ignores properties it does not know.

#### When to send

- ``is: true`` when a keystroke leaves text in the input line that counts as typing, and the player was not already typing.
- ``is: true`` again with the same ``since`` when a keystroke comes at least ``repeat`` seconds after the last message. The repeat keeps the indicator alive on other clients, and lets a player who arrives later see it. A client must not repeat less often than asked, or others stop seeing the player before they stop typing.
- ``is: false`` when the line is sent, when the input is cleared or left blank, when the line stops counting as typing (for example, the player erased the command), when the player turns off sending, and after ``idle`` seconds with no keystroke.

A client does not send a message per keystroke, and never reports while its input is hidden, such as at a password prompt.

#### Which lines count

A client should use the server's prefixes. The server knows its own commands, and its list keeps commands such as ``look`` or ``inventory`` from showing as typing.

- If the list has prefixes, report a line only when it starts with one of them.
- If the list is empty, or the server sent none, the server wants to hear about any line, so report every line the player types.

A client that has a good reason to use its own rule may do so, and may let the player choose, but should not report lines the server's list leaves out.

### Client.Typing.Local.Event

Sent by the server to the players in the typer's room when the typer's state changes. The payload lists changes only, with one entry for each player who started, is still, or stopped typing. One message can carry several entries, for example when several players leave a room together.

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

An empty list tells the client to forget everyone it has for this scope. The server sends it to a player who just moved:

````json
Client.Typing.Local.Event []
````

#### Entry

| Property | Type    | Required      | Description |
| -------- | ------- | ------------- | ----------- |
| name     | string  | **Mandatory** | The typer's name as the receiving player would see it. UTF-8, no color codes |
| id       | string  | **Mandatory** | A stable identifier for the typer's character, as an opaque string |
| is       | boolean | **Mandatory** | ``true`` if the typer is typing, ``false`` if they stopped |
| since    | integer | **Mandatory** with ``is: true`` | When this stretch of typing started, in milliseconds since 1970-01-01 UTC. Left out with ``is: false`` |
| ttl      | integer | **Optional**  | A hint for how many seconds to keep showing this entry without hearing about the same typer again. See [ttl](#ttl). Left out with ``is: false`` |
| room     | string  | **Optional**  | The room, as an opaque string |

Every scope's ``Event`` carries ``name``, ``id``, ``is``, ``since`` and ``ttl``. A scope may add a field that says which one it is, as ``Local`` does with ``room``.

``room`` lets a client tell this room's typers from those of a room its player has left, even when messages arrive during a move. When sent, it is the identifier the server already gives the room elsewhere, such as ``num`` in ``Room.Info`` (written as a string) or ``id`` in ``mudstd.room``, so a client can match the two. A server that keeps room numbers private, for example to discourage automapping, leaves it out or sends any value that stays the same for that room, such as a salted hash.

### What the server does

The server tracks, for each connection, whether it is typing and its ``since``. It reports each player once, however many connections they have:

- A player is typing while any of their connections is typing.
- The server sends ``is: true`` when the first of a player's connections starts, and again on each repeat from any of them. ``since`` is the earliest among the connections typing.
- The server sends ``is: false`` when the last of them stops.
- A connection that closes, or that is not heard from for longer than a receiver would keep showing it (see [ttl](#ttl)), stops typing.
- When a player leaves a room, the server sends ``is: false`` for them to the players in the room they left, and an empty list to the player who moved.
- The server leaves out players who cannot see the typer (for example, because the typer is hidden), and players the typer could not speak to (for example, because of an ignore list). The typer is never told about themselves.
- The server ignores ``State`` from a connection with no player logged in.
- The server limits how often it relays ``State`` from one connection, so a client that starts and stops in a loop cannot flood a room. About one change a second is enough.

#### since

``since`` marks one stretch of typing. It stays the same on every repeat, so a receiver can tell "still typing" from "started again" by comparing values, without comparing clocks. Showing how long someone has been typing does compare the typer's clock with the receiver's, so that figure is approximate.

``since`` does not fit in 32 bits. Read it as a 64-bit integer or a double.

The server keeps ``since`` as sent when it is a whole number no more than a few minutes after the server's clock and no more than an hour before it. Otherwise it uses the time the message arrived. Allowing a little future skew keeps the value the same across repeats from a client whose clock runs slightly fast.

#### ttl

A client stops showing a typer it has not heard about for a while, so that a typer whose stop message is lost does not stay shown. ``ttl`` is the server's hint for how long to wait.

Without ``ttl``, a client waits ``repeat`` plus ``idle`` from ``Settings``, plus 10 seconds. With the defaults that is 30 seconds. While someone types, the longest gap between messages about them is just under ``repeat`` plus ``idle``, so anything shorter would make them flicker out mid-sentence. A server sends ``ttl`` only to ask for longer than that, and a client may cap it.

### Client behaviour

- Key entries by scope, ``id``, and the scope's own field (``room`` for ``Local``) when there is one.
- On ``is: true``, show the typer and reset their expiry to now plus ``ttl``.
- On ``is: false``, remove the entry.
- On an empty list, remove every entry for that scope.
- On a ``Client.Typing.Local.Event`` entry whose ``room`` differs from the entries held, drop the held entries first, because the player has moved. A client that also reads a room package drops them as soon as that package reports the move.
- Drop every entry when the connection closes.
- Treat a malformed entry (no ``id``, or ``is`` unreadable) as absent.
- Cap ``ttl`` (a few minutes is enough) and the number of entries kept, and remove control and bidirectional-override characters from ``name`` before showing it.

#### Showing it

- Keep the indicator apart from the game's text, so it never mixes into a log or a trigger.
- Do not rely on colour alone, and keep any animation subtle for players who ask for reduced motion.
- For screen readers, announce a typer once when they start, and let the player turn announcements off.

### Booleans

Send ``is``, and the body of ``Listen`` in the advanced implementation, as JSON ``true`` or ``false``. On reading, also accept ``1`` and ``0``, and the strings ``"true"`` and ``"false"``, as some MUD drivers write them. Anything else is unreadable, and an absent value is never read as ``false``.

### Privacy

- An entry describes a player. Nothing in it shows how many connections the player has.
- Whether to send typing, and whether to show it, is the client's choice. A client may give the player a setting for each, and acts on it by not sending ``State`` and by not showing what arrives (or, in the advanced implementation, by sending ``Listen false``).
- A server must not tell a player about a typer they could not otherwise see. A typer who becomes hidden mid-sentence may stay shown to others until their entry expires.

## Advanced implementation

The advanced implementation is version 2 of the package. A client that supports it lists ``Client.Typing 2`` instead of ``Client.Typing 1``, and a server that supports it says so with ``version`` in ``Client.Typing.Settings``. The version in use is the lower of the two: the version the client lists, and the server's ``version`` (1 when absent). Version 2 features are used only when both sides say 2. A version 2 server talking to a version 1 client leaves out the version 2 messages, and a version 2 client talking to a version 1 server does the same.

Further scopes are listed in ``Core.Supports`` on their own, the same way as ``Local``, at version 1. The table says what happens when the other side does not implement a feature.

| Feature | Messages | When the other side is simple |
| ------- | -------- | ----------------------------- |
| A pattern in addition to prefixes | ``Client.Typing.<Scope>.Pattern`` | The server sends it only to a client that lists ``Client.Typing 2``. A version 1 client uses ``Prefixes`` alone |
| The client stops and starts hearing a scope | ``Client.Typing.<Scope>.Listen`` | The client sends it only to a server whose ``Settings`` says version 2. A client that never sends it is listening. Against a version 1 server, the client does not show what arrives |
| Channels | ``Client.Typing.Channel.Prefixes``, ``.State``, ``.Event`` | A simple client does not list ``Client.Typing.Channel``, so it gets none of them. A channel line it counts as typing is reported to the room, so a server that offers channels should send ``Local.Prefixes``, which keeps channel commands out. A simple server sends no ``Prefixes``, so an advanced client never reports a channel |
| The whole game | ``Client.Typing.Global.Event`` | Sent only to clients that list ``Client.Typing.Global``, and only by a game that turns it on |
| Further scopes | ``Client.Typing.<Scope>.Event``, such as ``CurrentScene`` | Sent only to clients that list the scope |

### Scopes

Every subpackage is a scope, with the same commands:

| Message                            | Direction        | Purpose |
| ---------------------------------- | ---------------- | ------- |
| ``Client.Typing.<Scope>.Prefixes`` | server to client | Lines that count as typing in that scope |
| ``Client.Typing.<Scope>.Pattern``  | server to client | A regular expression for more lines that count, in addition to ``Prefixes``. Optional |
| ``Client.Typing.<Scope>.State``    | client to server | The player started, is still, or stopped typing a line going to that scope |
| ``Client.Typing.<Scope>.Listen``   | client to server | Whether the client wants that scope's events |
| ``Client.Typing.<Scope>.Event``    | server to client | Who started or stopped typing in that scope |

A scope the client types into (``Local``, ``Channel``) has all of them. A scope the server works out for itself (``Global``, ``CurrentScene``) has only ``Event`` and ``Listen``.

Every scope is turned on the same way as ``Local`` in [Starting](#starting): the client lists it in ``Core.Supports``, the server answers with that scope's ``Prefixes`` if it has any, and the server sends a scope's messages only to clients that list it. Listing ``Client.Typing.Local`` does not turn on any other scope, and neither does listing ``Client.Typing``.

````
Core.Supports.Add [ "Client.Typing 2", "Client.Typing.Local 1", "Client.Typing.Channel 1", "Client.Typing.Global 1", "Client.Typing.CurrentScene 1" ]
````

``Core.Supports.Remove [ "Client.Typing.Channel" ]`` takes a scope back out, for a client that no longer supports it. A client that supports a scope but whose player does not want to see it keeps it listed and sends ``Listen false``.

The client reports into the scope the line is going to: a line that matches a channel's prefixes goes to ``Client.Typing.Channel.State``, and any other line that counts as typing goes to ``Client.Typing.Local.State``. A connection types one line at a time, so a ``State`` in one scope ends that connection's typing in any other. The client does not need to send ``is: false`` to the old one. When the line moves to another scope, the client starts a new stretch there, with a new ``since``.

The server tracks the scope each connection is typing in, and anything the scope adds, such as the channel, and reports each player once per scope, as in the simple implementation. It works out the scopes the client does not type into: ``Global`` from typing in any scope, ``CurrentScene`` from typing in the room.

### Reserved names

These names have a fixed meaning under ``Client.Typing``. A server never uses them for anything else.

| Name | Kind | Meaning |
| ---- | ---- | ------- |
| ``Settings`` | Command | The package's own settings, sent by the server as ``Client.Typing.Settings``. No scope is named ``Settings`` |
| ``Local`` | Scope | The room the receiving player is in |
| ``Channel`` | Scope | Channels the receiving player listens to |
| ``Global`` | Scope | Everyone in the game |
| ``Prefixes``, ``Pattern``, ``State``, ``Listen``, ``Event`` | Commands | The commands of a scope, as in the table above. A scope does not use them for anything else, and does not name a scope after them |

Every other name under ``Client.Typing`` is free for a server to use as a further scope, such as ``CurrentScene``.

### Pattern

A server whose commands a list of prefixes cannot describe well can send a regular expression as well as ``Prefixes``. A line counts if it starts with one of the prefixes or matches the pattern. Every line counts only when both are empty.

````json
Client.Typing.Local.Pattern "^(say|pose|emit)\\b|^[\":;]"
````

For ``Channel``, one item per channel, beside ``Channel.Prefixes``:

````json
Client.Typing.Channel.Pattern [
  { "channel": "newbie", "pattern": "^\\+?(newbie|nb)\\b" }
]
````

- The pattern must start with ``^``, so it matches from the start of the line, as a prefix does. Every alternative at the top level starts with ``^``.
- It must not contain an end anchor (``$``, ``\z`` or ``\Z``). It describes how a line starts, and the player has not finished typing it.
- Write it in the syntax common to ECMAScript and PCRE, without lookbehind or backreferences. The client matches it ignoring case, so the pattern carries no flags.
- The server sends it to clients that list ``Client.Typing 2``, once the client lists the scope and again whenever it changes. An empty string, or no ``Pattern`` at all, adds nothing.
- A version 1 client never receives it and uses ``Prefixes`` alone, so a server that sends a pattern still sends prefixes for the lines they can describe. An empty ``Prefixes`` means "any line" to such a client.
- A client ignores a pattern that breaks these rules or that it cannot compile, and uses ``Prefixes`` alone. It caps the pattern's length and the time spent matching, since the pattern comes from the server.

### Listen

A client tells the server whether it wants a scope's events with that scope's ``Listen``, for example because its player turned off seeing who types on channels:

````json
Client.Typing.Channel.Listen false
````

- The body is a boolean. A client sends it only when it lists ``Client.Typing 2`` and the server's ``Settings`` says ``version`` 2. A client that lists a scope and never sends ``Listen`` is listening.
- With ``false``, the server stops sending that scope's ``Event`` to this connection. It goes on sending the scope's ``Prefixes``, so the client can still report its own typing there.
- With ``true``, the server sends that scope's ``Event`` again. It may follow with an entry for each player typing in that scope now, so the client does not wait for their next repeat.
- ``Listen`` is about what this connection hears. It changes nothing about whether the player's own typing is reported, which is up to the client sending ``State``.
- It lasts for the connection. A client that reconnects sends it again.
- A server does not tell other players who has sent ``Listen false``.

### Client.Typing.Channel

Channels the receiving player listens to. Listeners hear a channel wherever they are, so typing on a channel is shown to the channel's listeners and not to the room.

#### Client.Typing.Channel.Prefixes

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

#### Client.Typing.Channel.State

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

#### Client.Typing.Channel.Event

Sent to the channel's other listeners when the typer's state on that channel changes. The server does not report a channel line in any other scope.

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

A client keys these entries by channel as well as ``id``, and drops the entries for a channel that leaves ``Client.Typing.Channel.Prefixes``. Tells go to one person and are not channels, so this scope does not cover them.

### Client.Typing.Global

Everyone in the game. ``Client.Typing.Global.Event`` tells a client who is typing anywhere, in any scope, for example to mark them in a player list.

It is off unless the game turns it on. On a busy game it sends every typing change to every client that lists it, and it tells players about typing in places they are not.

#### Client.Typing.Global.Event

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

### Further scopes

A server can add a scope for any other place a player writes, as a subpackage. A server adding one should:

- Name it for where the receiving player sees the typing, in the same style. Never one of the [reserved names](#reserved-names).
- Add a field naming which one (a scene id, a group id), so a client with several open can sort the entries.
- Keep the shared fields unchanged, so one client parser reads every scope.

#### Example: Client.Typing.CurrentScene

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
