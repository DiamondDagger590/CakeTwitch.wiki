# Configurations
Configurations are used to create different templates that will parse every action that happens on every platform. For example, there you can define what happens if someone donates 100 bits, or how the chat will look on MineCraft, or if the player will see the chat in MineCraft. Configurations requires from different sections, but every section and configuration is usually optional, meaning that they are disabled by default.

## Commands
On every section and option, you'll end up finding commands. Commands are made to allow the usage of MineCraft commands with multiple options, like the executor, if it's executed as OP, or the amount of repeats. Commands follows the next pattern:

`[parameters] command`

Parameters are used to define the properties of every command. This are the ones that you can actually use:

* **executor**: The ones that executes the commands. Can be:
    * **@all**: Everyone in the server
    * **@console**: Bukkit console
    * **@streamer**: The same streamer
    * **@viewers**: The streamer and the viewers
    * **player-ign**: A defined player name. Ex: [executor=DarkPanda73] say hi :D
* **repeat**: The amount of times it'll repeat. Can be:
    * **@bits**: The amount of bits will be the amount of times it'll repeat
    * **@raid**: The amount of viewers will be the amount of times it'll repeat
    * **number**: A normal static number
* **op**: Allows the executors to execute this commands as OPs
* **delay-in**: The amount of seconds before the command starts
* **delay-out**: The amount of seconds to leave after the command is executed
* **queue**: Add the command to a list where every command is executed one by one
* **must-be-registered**: Add the command to a queue list waiting for the user to link his account if the channel doesn't have any Minecraft account linked
* **must-be-connected**: Add the command to a queue list waiting for the user to be online on the server
* **executor**: The user to be used for PlaceholderAPI placeholders. Can be:
    * **@streamer**: The same streamer
    * **@user**: The viewer who caused the event
    * **@executor**: The one executing the command

Parameters are split by `,`:

`[parameter1=value,parameter2=value,...] command`

## Conditions
With conditions, you can define which amount should be achieved to execute a group of commands. Conditions are optional, in a way you can just make the event section and directly set there the commands, but depends on the kind of event too. To do this, you have to split all the commands in multiple groups. This is the base for every event with conditions:

``` yaml
{event}:
  {section id}:
    conditionals:
      {condition name}: "{logical comparison}"
    effects:
    - "Command1"
    - "Command2"
    - ...
```

This is the base for an event without conditions:
``` yaml
{event}:
- "Command1"
- "Command2"
- ...
```

You can use the following logical comparators:

* `>: Greater`
* `>= | =>: Greater or equal`
* `=: Equal`
* `<: Lower`
* `<= | =<: Lower or equal`

Also you can define multiple conditions, meaning that you can also make ranges like in the next example:

`<200` Lower than 200

`>=200;<500` Greater or equal to 200 and lower than 500

`>=500 Greater` or equal to 500

With the previous example, this means that a group will be executed for the range of 0-199 bits, another for the range of 200-499 bits and another for any donation with 500 or more bits.

Every event has this base, but the condition name is different, and some of them can have multiple kind of commands.

### Raids
Raids don't have any special format, so it can follow any of the previous mentioned models.

The condition name to use is `raids-amount`.

### Subscriptions
Subscriptions can't go directly to the effects section, meaning that you can't follow exactly the base used without conditions, you must create two additional sections, one called `effects` and the other one called `if-gifted`. This last one is executed when the subscription is gifted to another player. Ex:

``` yaml
{event}:
  effects:
    - "Command1"
    - "Command2"
    - ...
  if-gifted:
    - "Command1"
    - "Command2"
    - ...
```

This split must be also created when using conditionals. One of them can be optional, but making them optional doesn't allow you to use the base without conditions, it exactly wants to have `{event}.effects` or `{event}.if-gifted`.

The condition name to use is `months-amount`.

### Bits
Bits doesn't have any special format, so it can follow any of the previous mentioned models.

The condition name to use is `bits-amount`.

## Permission
The field `permission` is used to define a permission for the configuration. Inside Minecraft, streamers can select any configuration they have available. If a configuration doesn't have this field or the permission is empty, any streamer will be able to access this configurations. This can be useful if you want to allow configurations with more content to be used for bigger streamers.

## Channel Points
Twitch uses UUIDs to identify which channel reward was used. It's not possible to use the name of the reward, so it means that you need to get the UUID of all the rewards to be used. Being that the case, this means that you have to do an specific configuration for a streamer so he can use this rewards and parse them into commands in Minecraft. You can use third party tools to get this UUIDs, but we offer you another way to get this UUIDs. Just by following this little guide:

1. Get into the registered channel
2. Redeem a reward
3. If the bot is correctly connected to the channel, you'll see the UUID of the reward in console

If you want this rewards to not execute any command and not spam the UUID in console, you'll have to register it into the configuration file anyway. To do this, you just have to take the UUID and set it in the `channelpoints` section like this:

``` yaml
channelpoints:
  {uuid}: []
```

## Messages
The `messages` section is used to manage the parsing of messages that comes from Twitch. Streamers and users that have joined the chat in MineCraft will be able to see any message in Twitch, depending on your configuration. You can define which messages will be shown, their format and the design of the subscriber icon that is added in case someone that sent a message is a subscriber in the channel. Also, you can allow Twitch users to send messages and use the MineCraft colors (This parses the color in MineCraft, but just in MineCraft). Finally, one useful option if you want to add more design to the messages, is the `commands-after-{type}-message` fields. After a message has been processed, CakeTwitch will execute a collection of commands, or not if it's defined as empty, including the message and their channel information.

## Placeholders
Every event has its own placeholders, but they usually have the same ones. Only differs in certain information like bits or subscription months. Here you have every placeholder for every event:

* **Bits**: %msg%, %donor%, %donor-uuid%, %donor-ign%, %bits, %ign%
* **Raid**: %user%, %user-uuid%, %user-ign%, %raid%, %ign%
* **Message**: %msg%, %user-uuid%, %user-ign%, %ign%
* **Reward**: %msg%, %user%, %user-uuid%, %user-ign%, %ign%
* **Subscription**: %msg%, %sub%, %sub-uuid%, %sub-ign%, %months%, %ign%
* **Subscription gift**: %msg%, %sub%, %donor%, %donor-uuid%, %donor-ign%, %months%, %ign%

The `-ign` and `-uuid` placeholders are used in reference to the ign and uuid of the twitch user that has made the action. If the ign and uuid aren't present on the CakeTwitch database, it's replaced with `?`.