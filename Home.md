# Meteor Butler Wiki
The Meteor Butler Addon is an expansion on the swarm module in Meteor client allowing further control over your accounts in-game
Here you will find documentation explaining everything you would need to know when using the Meteor Butler Addon.

---
### Usage Guide for SwarmManager Command

The `manager` command provides various functionalities for managing your swarm of accounts in-game. Here's a detailed guide on how to use each sub-command:

#### `chat`
- Usage: `.manager chat <message>`
- Description: Send a message as all the swarm members.
- Example: `.manager chat Hello, Swarm!`

#### `list`
- Usage: `.manager list`
- Description: Lists all connections to the swarm server.
- Example: `.manager list`

#### `kick`
- Usage: `.manager kick <player>`
- Description: Kicks a player from the swarm.
- Example: `.manager kick IHaveTooManyBots`

#### `toggle`
- Usage: `.manager toggle <module> [on/off]`
- Description: Toggles a module on or off for all swarm members.
- Example: `.manager toggle timer on`

#### `settings`
- Usage: `.manager settings <module> <setting> <value>`
- Description: Changes a setting value for a module for all swarm members.
- Example: `.manager settings timer multiplier 4`

#### `spread`
- Usage: `.manager spread <radius>`
- Description: Spreads all swarm members in a circle around the player.
- Example: `.manager spread 10`

#### `here`
- Usage: `.manager here [player]`
- Description: Paths swarm members to the host location.
- Example: `.manager here` or `.manager here IHaveTooManyBots`

#### `goto`
- Usage: `.manager goto <y>` or `.manager goto <x> <z>` or `.manager goto <x> <y> <z>`
- Description: Paths all swarm members to specified coordinates.
- Example: `.manager goto 64` or `.manager goto 100 64 200`

#### `rotate`
- Usage: `.manager rotate absolute <pitch> <yaw>` or `.manager rotate player <player>`
- Description: Rotates all swarm members to an absolute or towards a player's direction.
- Example: `.manager rotate absolute 90 180` or `.manager rotate player Notch`

#### `follow`
- Usage: `.manager follow <player> [circle <radius> <update-frequency>]`
- Description: Makes swarm members follow a player with optional formations. Lower update frequencies may lag your client, or use up bandwidth. The update frequency is in milliseconds.
- Example: `.manager follow GoodPlayer circle 5 2000`

#### `leaveserver`
- Usage: `.manager leaveserver`
- Description: Instructs all swarm members to leave the current server. (Will currently crash all members and the host)

#### `closegame`
- Usage: `.manager closegame`
- Description: Instructs all swarm members to close their games.

#### `stop`
- Usage: `.manager stop`
- Description: Stops all swarm members' baritone processes.

#### `raw`
- Usage: `.manager raw all <packet>` or `.manager raw dm <target> <packet>`
- Description: Sends a raw packet to all swarm members or a specific one.
- Example: `.manager raw all [CHAT] Hello, Swarm!` or `.manager raw dm IHaveTooManyBots [BARITONE] gotoxz 0 0`
