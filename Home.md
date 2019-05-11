Minecraft Custom Simple Help tested on 1.8.9 and 1.14

## How to setup?
Drag and drop the .jar on your plugins folder and then restart the server.

## How to add custom /help <arguments>
1. /simplehelp add <arguments>
2. Edit the path of your arguments in the custom-help.yml
3. /simplehelp reload
4. Done!

## Commands and permissions
| Commands | Permissions | Action |
| --- | --- | --- |
| `/help` | - | Send the message that you configured for the default-help |
| `/help <arguments` | Permissions can be set up on the custom-help.yml | Send the message that you configured in the config| 
| `/simplehelp` | simplehelp.admin | List down all simplehelp commands | 
| `/simplehelp reload` | simplehelp.admin | Reload the custom-help.yml |
| `/simplehelp add <arguments>` | simplehelp.admin | Add a new arguments on your config and commands |
| `/simplehelp remove <arguments>` | simplehelp.admin | Remove an existing arguments from your config and commands |

## custom-help.yml example (Updated 11/5/2019 | d/m/y)
```yaml
# This is the default /help message.
no-permissions: "&cYou have no permissions to use this commands."
default-help:
  - "&a--------------------------"
  - "&7This is a custom help plugins"
  - "&7made by Mukri.xyz!"
  - " "
  - "&7Make sure to setup the following plugins by adding your custom arguments on the custom-help.yml!"
  - "&a--------------------------"

custom-help:
  # This is the arguments /help <arguments> | eg /help 1 |
  # We recommend you to use only lowercase for the arguments.
  # Available placeholders:-
  # %name% | %displayname% | %level% | %death% | %kills% | %damage_dealt%
  # %gamemode% | %chest_open% | %fish_caught% | %item_enchanted% | %mobs_killed%
  '1':
    # You can use your own permissions
    permission: "your.permissions"
    # There is a custom placeholder such as %name%
    message:
      - "&aThis is the first line"
      - "&cThis is the second line"
      - " "
      - "&cdo /help <arguments> for next page"
```
