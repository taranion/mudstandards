---
sidebar_label: loci.clihelper
---
Source: [LociTerm](https://github.com/RahjIII/lociterm/blob/dev/docs/loci_clihelper.md)

# GMCP Loci.Clihelper

*The Loci.Clihelper GMCP package provides a client and server with completion
actions and typing notifications for clients that rely on a Telnet line-mode
style local editor instead of Telnet character-at-a-time mode.*

Telnet character-at-a-time mode is required for Visual Terminals and is the
most common operating mode for Telnet connections, outside of traditional MUD
games.  It provides the server with direct access to keystrokes as they are
being typed, and allows the server to provide a standard CLI for clients with a
hardware keyboard.

Mobile devices and tablets don't typically have a hardware keyboard.  They must
rely on an on-screen IME (Input Method Editor) for text entry into a 'text
widget'.  Accurately translating IME generated text from a text widget into
corresponding VT terminal key presses is a difficult problem for a variety of
reasons, not the least of which is that most IME keyboards don't present all of
the editing keys that appear on a standard hardware keyboard.  Keys like TAB,
Ctrl, and arrows are noticeably absent.  

MUD servers have also traditionally left out the server side CLI function, and
have relied on client side local line-mode editing instead, usually to good
effect.

Although different from hardware keyboard character-at-a-time entry, local
line-mode editing is powerful, expressive, and provides excellent local
features such as spell checking, history, and speech-to-text entry.  

A shortcoming of line-mode style editing is that *it can only provide fully
entered lines of text to the server*.  There is no way for the server to
provide basic features like tab completion, history functions, or typing
notifications that users of VT mode terminals enjoy in a server provided CLI.

The Loci.Clihelper module helps provide that missing server side functionality
for local line-mode users.

# Protocol Specification

## Client must support:  "Loci.Clihelper 1"

If client claims support, server will acknowledge its desire to use the
protocol by sending a Loci.Clihelper.Config {} message.  The message may
contain a set of configuration options that the client should try to honor.
The client acknowledges the request by sending its configuration back to the
server, after which, either side may begin to send messages asynchronously.
The client MUST NOT send any Loci.Clihelper messages to the server until the
client has received a Loci.Clihelper.Config {} message from the server.

## Summary of Commands

Package | Sent By | Use |
--------|---------|-----|
Loci.Clihelper.Config | Both | Enables Clihelper, sets options |
Loci.Clihelper.Complete | Client | Submits client CLI input for replacement |
Loci.Clihelper.Replace | Server | Replaces client CLI input |
Loci.Clihelper.Typing | Both | Sends notification of typing events |



## Server to Client messages: 

### Loci.Clihelper.Config 

````json
Loci.Clihelper.Config { 
	<optional Configuration Options>
}
````

THIS IS THE FIRST MESSAGE IN THE PROTOCOL.

This message acknowledges support, and activates the Loci.Clihelper GMCP module
with the provided configuration values.  Note that configuration values are
OPTIONAL.  Any unspecified values are left unmodified by the client.

The recommended default values for clients are shown above.

If no values are specified by the server, an empty object {} should still be
sent by the server.

JSON Boolean values may be "truthy" integers instead of the standard 'true' and
'false' values, but servers are encouraged to use true/false values when
possible.

This message may be sent multiple times, and at any time by the server to
configure or to reconfigure the client.  Note that the client MUST respond to
this message with its updated full configuration, including the client settings
for values that were not specified in the server request.

It is valid and intended (although not required) that a server may send an
empty config to both enable the protocol, and to discover the client's current
configuration.  The server may then immediately send a more specific
configuration to the client.

The meaning of the values shown above are described further down in this
document.

### Loci.Clihelper.Replace 

````json
Loci.Clihelper.Replace {
	"line": <required string>,
	"cursor": <optional integer>,
	"suggest": <optional [array of strings]>
}
````

The server wishes to replace the current content of the client's text-entry box
with the contents of ``line``.  

If present, ``cursor`` corresponds to the new location of the insert cursor
within the line.  The cursor should always be between 0 and the length of the
line, inclusive.  If not included, the cursor is assumed to be at the end of
the line.

If present, ``suggest`` contains an array of strings listing possible
completion choices.  How the client presents the suggestions to the user is up
to the client.

This message is typically sent in response to a Loci.Clihelper.Complete {}
request from the client, to replace the line with a tab-completed version.
However, take note that the server may send this message at any time,
regardless of whether a completion request was sent previously or not, and the
client is expected to honor it.

Similarly, the server does not have to send a Loci.Clihelper.Replace message in
response to a completion request, particularly if no change needs to be made to
the input line.

### Loci.Clihelper.Typing 

````json
Loci.Clihelper.Typing {
	"state": <optional string, "start","active","pause","stop">,
	"from": <optional string or array of strings>,
	"text": <optional string>
}
````

The message notifies the client of a typing event from some other player, or
group of players.

``state`` is an optional string corresponds to one of the Loci.Clihelper typing
states, and defaults to ``active`` if not present.

``from`` is an optional server provided identifier, and is meant to be the name
of another player who is typing.  Names may be shown to the player if no
``text`` is provided in the message.  If more than one player is typing, the
value may be expressed as a json array of player names.

``text`` is a message like "Bob is typing..." or "Multiple people are hammering
keys." that should be displayed by the client in some fashion.  Note that this
is plain text.  ANSI control codes will NOT be interpreted.

Note that for compatibility with custom clients, it is acceptable for the
notification to contain additional values that are not specified here. A client
implementation should quietly ignore values that it does not understand.


## Client to Server messages: 

### Loci.Clihelper.Config 

````json
"Loci.Clihelper.Config" { 
	<required Configuration Options>
}
````

THIS IS THE SECOND MESSAGE IN THE PROTOCOL.

This message acknowledges the server having enabled the Loci.Clihelper GMCP
module, and is sent immediately after receiving a Loci.Clihelper.Config message
from the server.  Note that the client is required to respond with ALL of its
operating parameters in this message, so that the server has a chance at
discovering all of the configuration parameters supported by the client.

If the server sent an unrecognized config value to the client, the client MUST
NOT echo the value back to the server.  The client should ignore unrecognized
config values.

If the client is unable to set one or more of the known operating parameters to
the requested value, it MUST return the value that it intends to use.  

The meaning of the values shown above are described further down in this
document.


### Loci.Clihelper.Complete

````json
Loci.Clihelper.Complete {
	line: <required string>,
	action: <optional string>,
	cursor: <optional integer>
}
````

Sent ONLY IF the configuration vale of "completion" is set to true

This message sends the entire contents of the text entry box as the value of
``line``, for processing by the server using the specified ``action``.  

The default action, which may be omitted, is "complete", and should be
interpreted as a request for standard "tab completion" of the command.

Actions are:

``complete`` - client requests 'tab completion' of the line, similar to the
user hitting the Tab key in a traditional CLI.  

``suggest`` - client requests 'tab completion suggestions' of the line, similar
to the user hitting the Shift-Tab in a traditional CLI. 

``historyUp`` - client informs that player has requested the next oldest entry
in the command history buffer, similar to the user hitting the up arrow in a
traditional CLI. 

``historyDown`` - client informs that player has requested the next newest
entry in the command history buffer, similar to the user hitting the down arrow
in a traditional CLI. 

NOTE that the text-input is unchanged by the action. A literal TAB character is
NOT placed into the buffer.  

The actions may be initiated by on screen buttons in the client, rather than
hitting a hardware key such as TAB, as hardware keys may not be available to
the user.  The client may decide to offer or hide an onscreen button depending
on the value of the ``complete`` config option.

If present, ``cursor`` corresponds to the location of the insert cursor within
the line.  The cursor should always be between 0 and the length of the line,
inclusive.  If not included, the cursor is assumed to be at the end of the
line.

### Loci.Clihelper.Typing 

````json
Loci.Clihelper.Typing {
	"state": <optional string, "start","active","pause","stop">,
	"context": <optional string>
}
````

Message is a typing event, sent based on the configured timing parameters.

``state`` describes the type of event.  If ``state`` is not 

``start`` - Sent when cli first changes from being empty.  Changes to the cli
due to local history substitution or replacement do not send the event.

``active`` - Sent periodically when the cli is changing due to user input.

``pause`` - Sent once after the idle timeout to indicate a pause in input.

``stop`` - Sent whenever the cli transitions back to an empty state.  Indicates
that event timers have been reset.

``context`` - If present, contains the initial part of the cli buffer, up to
the configured number of (space separated) words.  Is used by the server to
decide whether the typing notification should be shown to other players, and to
which players it should go.  

Example: ``"context": "tell bob"`` the player is typing a command that may only
apply to a particular character (a "tell" command to "bob").  The server may
decide to alert bob about the player's input.

Example: ``"context": "say will you"`` the player is typing a "say" command to
a room of players.  The server may choose to notify everyone in the room.

Example: ``"context": "gossip There"`` the player is typing a command that will
send a message to the "gossip" channel.  The server may choose to notify
players in that channel.

## Configuration Options	

The Clihelper protocol enables finer control over the timing of typing events,
which events should be sent, and whether certain functions are available to the
server and the client.  

|Value    |Type     |Default | Description |
|---------|---------|--------|-------------|
|complete |boolean  |true    |Client should send tab-completion events to server |
|announce |true     |true    |Client should announce typing notifications |
|start    |boolean  |true    |Send a start event as soon as possible, on first character |
|after    |double   |5.0     |Withhold all active/pause events until 'after' seconds of typing |
|active   |boolean  |true    |Send active events when typing has occurred. |
|context  |integer  |2       |Include this many words of context in the event |
|every    |double   |1.0     |Active events may be sent every seconds while typing |
|pause    |boolean  |true    |Send a single pause event when typing is idle |
|idle     |double   |1.0     |Pause event may be sent after idle seconds |
|stop     |boolean  |true    |Send a stop event when typing has been submitted or cleared |

The boolean options control whether the corresponding event should be sent, or
suppressed.

If the ``announce`` option is set to false, the client will NOT be able to
display typing notifications sent from the server.  This may be by user
preference, or by a limitation of the client implementation.  If the server
needs to send typing notifications, it should make other arrangements such as
sending them 'in-band' in the Telnet stream.  Either side may set this option.

If the ``complete`` option is set to false, the server will NOT process any
completion events, and the client should not send them.  Based on this option,
the client may wish to show or hide tab completion buttons, and provide local
options instead.

The double options provide timing information, expressed in seconds.  The
resolution of the timers is expected to be in milliseconds or finer.

The ``context`` parameter is an integer, and specifies the number of white
space separated words that should be sent along with an event.  Note that the
actual input line may contain multiple white space characters.  A valid
javascript line for converting the data in a clibuffer into N words of context
might look like:

````js
context = clibuffer.split(/\s+/).slice(0,N).join(' ');
````

Also note that if ``context`` is zero, it does not need to be included in the
report.

## Typing Event Flow

The typing event timers and filters provide a way to limit the frequency and
types of messages that the client sends to the server, based on how the server
intends to use the information.  This is to lower the burden on the server and
on the client's upstream network connection.  While the default protocol values
are reasonable, it is a good idea for the server to disable any event messages
that it is not planning on using, and to lower the event reporting rates to the
minimum it requires.  While it is possible to have the client generate an event
for every keystroke or input change, it isn't recommended.  If that frequency
is required, moving to Telnet character-at-a-time mode may be the better
option.

### Typing Event Timers

On input from the player or expiration of the ``idle`` timer:

1. If timers are not active, send 'start' event, and begin the timers.
2. Suppress any 'active' and 'pause' events for ``after`` seconds.
3. If typing has occurred, and ``every`` seconds have passed since last event, send an 'active' event.
4. If typing has NOT occurred, and ``idle`` seconds have passed since last 'active' event, send a 'pause' event.
5. If CLI was submitted, deactivate timers, send 'stop' event.
6. If CLI was cleared, deactivate timers, send 'stop' event.

Event messages are suppressed from the network if their corresponding
configuration option is set to false.

## Example Session

This example is from the viewpoint of the client.  Messages labeled GMCP IN
were sent by the server.  Messages labeled GMCP OUT were sent by the client.

GMCP IN: 
````json
Core.Enable {}
````

GMCP OUT: 
````json
Core.Hello {
    "client": "LociTerm",
    "version": "2.23.0"
}
````

GMCP OUT: 
````json
Core.Supports.Set [
    "Char.Login 2",
    "Loci.Hotkey 2",
    "Loci.Menu 1",
    "Loci.Clihelper 1",
    "Client.Media 1"
]
````
(The client has announced that it could run Loci.Clihelper if asked.)

GMCP IN: 
````json
Loci.Clihelper.Config {
    "complete": true,
    "start": true,
    "active": true,
    "after": 4,
    "every": 1,
    "context": 2
}
````
(The server has decided to take advantage of LociClihelper, and has requested a
specific set of operating parameters.)

GMCP OUT: 
````json
Loci.Clihelper.Config {
    "complete": true,
    "start": true,
    "after": 4,
    "active": true,
    "context": 2,
    "every": 1,
    "pause": true,
    "idle": 1,
    "stop": true,
    "announce": true
}
````
(The client has sent the complete set of operating parameters to the server.
Loci.Clihelper is now enabled.)

In the following exchange, the player types `look at that fine scimit<TAB>right
there.` over a period of several seconds.

GMCP OUT: 
````json
Loci.Clihelper.Typing {
    "state": "start",
    "context": "l"
}
````
(The client sent the start message as soon as the player hit 'l')

GMCP OUT: 
````json
Loci.Clihelper.Typing {
    "state": "pause",
    "context": "look at"
}
````
(The player paused typing for a second)

GMCP OUT: 
````json
Loci.Clihelper.Typing {
    "state": "active",
    "context": "look at"
}
````
(The player continued typing)

GMCP OUT: 
````json
Loci.Clihelper.Typing {
    "state": "active",
    "context": "look at"
}
````
(Four seconds later, and the player is still typing)

GMCP OUT: 
````json
Loci.Clihelper.Typing {
    "state": "pause",
    "context": "look at"
}
````
(the player pauses, thinking about how to spell 'scimitar')

GMCP OUT: 
````json
Loci.Clihelper.Complete {
    "line": "look at that fine scimit",
    "cursor": 24
}
````
(the player asks for tab completion on the current line)

GMCP IN: 
````json
Loci.Clihelper.Replace {
    "line": "look at that fine scimitar ",
    "cursor": 27
}
````
(The server replaces the current input line, and moves the cursor to the end.)

GMCP OUT: 
````json
Loci.Clihelper.Typing {
    "state": "active",
    "context": "look at"
}
````
(The player continues typing.)

GMCP OUT: 
````json
Loci.Clihelper.Typing {
    "state": "stop"
}
````

(The player has submitted the line of text, and is no longer typing.)

TELNET OUT: 
````
look at that fine scimitar right there.
````

