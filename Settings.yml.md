`#--------------------------------------------------------------------------#
#                                                                          #
#                       _        _            _ _       _                  #
#                      | |      | |          (_) |     | |                 #
#              ___ __ _| | _____| |___      ___| |_ ___| |__               #
#             / __/ _` | |/ / _ \ __\ \ /\ / / | __/ __| '_ \              #
#            | (_| (_| |   <  __/ |_ \ V  V /| | || (__| | | |             #
#             \___\__,_|_|\_\___|\__| \_/\_/ |_|\__\___|_| |_|             #
#                                                                          #
#  _                  _                                     _     ___ ___  #
# | |_ _ _    ___ ___| |___ _____ ___ ___ ___ ___ ___ ___  |_|___| . |_  | #
# | . | | |  |  _| -_| | .'|     | . | .'| . | . |  _| . | | | . |_  |_  | #
# |___|_  |  |_| |___|_|__,|_|_|_|  _|__,|_  |___|_| |___|_| |___|___|___| #
#     |___|                      |_|     |___|           |___|             #
#                                                                          #
#--------------------------------------------------------------------------#

#---{MySQL}
#
# Use this section to connect CakeTwitch to your MySQL database. In case it's
# disabled, CakeTwitch will use SQLite instead. Use another table prefix in
# case you're gonna use a database shared with other plugins.
#
#---

MySQL: 
  Hostname: localhost
  Database: server
  Username: admin
  Protocol: 'jdbc:mysql:'
  Password: admin
  Table_prefix: ''
  Parameters: sslMode=DISABLED&connectionTimeout=3000&socketTimeout=3000
  Enable: false
  Port: 3306

#---{Bots}
#
# Use this section to configure the bots' settings. Actually you can make CakeTwitch
# start the bots when a streamer joins, without making him start it manually.
#
#---

Bots: 
  Start-on-join: false

#---{Twitch}
#
# Use this section to set the Twitch settings. Actually, you can define if you
# want users to verify their channels posting their account UUID on the twitch chat.
#
#---

Twitch: 
  Requires-UUID-verification: true
  Grant-streamer-privileges-on-register: false
  Commands-after-granting-privileges: 
  - lp user %ign% parent add TwitchStreamer
  Commands-after-revoking-privileges: 
  - lp user %ign% parent remove TwitchStreamer
  Updater: 
    Updater-client-id: ''
    Updater-client-secret: ''
    Update-timer-in-minutes: 5

#---{Resource Packs}
#
# Use this section to configure the available resource packs for the streamers.
# Every resource pack uses the next format:
#     '{Name in the inventory}:{Permission}:{URL to the file}'
#
#---

Resource-packs: 
- '&eTwitch Resource Pack (Only cheers):caketwitch.rp.test:http://files.darkpanda73.net/Cake_Twitch_Integration.zip'

#---{Commands}
#
# Here you'll be able to edit the information of all the commands,
# allowing you to set custom names to them, and also for the
# subcommands. Basically, the same information used to create this
# commands internally, can be edited here.
#
#---

Commands: 
  CakeTwitch: 
    Enable: true
    Name: CakeTwitch
    Aliases: 
    - ct
    Usage: /CakeTwitch [command/help]
    Description: Get all CakeTwitch commands
    Permission: ''
    Subcommands: 
      Help: 
        Name: help
        Aliases: 
        - h
        Usage: /CakeTwitch help [page]
        Description: Get all the commands
        Permission: ''
      Pack: 
        Name: pack
        Aliases: 
        - p
        Usage: /CakeTwitch pack
        Description: Open an inventory to get all the available Resource Packs
        Permission: CakeTwitch.Pack
      TwitchUsers: 
        Name: twitchusers
        Aliases: 
        - tu
        Usage: /CakeTwitch twitchusers
        Description: Open an inventory with all the registered twitch users
        Permission: CakeTwitch.TwitchUsers
      Reload: 
        Name: reload
        Aliases: 
        - r
        Usage: /CakeTwitch reload
        Description: Reload the plugin
        Permission: CakeTwitch.Reload
      Test: 
        Name: test
        Aliases: 
        - t
        Usage: /CakeTwitch test <channelpoints|subscriptions/subscriptionsgift/bits/raids>
          <UUID|numerical value> [player]
        Description: Test your configuration by simulating events
        Permission: CakeTwitch.Test
      SQL: 
        Name: sql
        Aliases: 
        - ''
        Usage: /CakeTwitch sql [command/help]
        Description: Get all CakeTwitch commands for the SQL management
        Permission: Horse.Admin.SQL
        Subcommands: 
          ParseFromSQLite: 
            Name: parsefromsqlite
            Aliases: 
            - pfs
            Usage: /CakeTwitch sql parsefromsqlite
            Description: Parse all the content from the SQLite file to the configured MySQL
              database (Only works if MySQL is disabled)
            Permission: HorseSQL.Admin.ParseFromSQLite
          ParseFromMySQL: 
            Name: parsefrommysql
            Aliases: 
            - pfm
            Usage: /CakeTwitch sql parsefrommysql
            Description: Parse all the content from the MySQL database to the configured SQLite
              file (Only works if MySQL is enabled)
            Permission: HorseSQL.Admin.ParseFromMySQL
          Help: 
            Name: help
            Aliases: 
            - h
            Usage: /CakeTwitch sql help <page>
            Description: Get all the commands for the SQL management
            Permission: ''`