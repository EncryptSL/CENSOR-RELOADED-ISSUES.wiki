# About configuration
Something small about configuration, every me plugin have configuration named like a config.yml or config.toml.
Server software have own implemented file framework with this framework can creating configs or manipulated with him.

Folders with yaml extension can see in CensoReloadedBukkit and CensorReloadedBungee but in CensorReloadedVelocity is toml.

## Why toml you are tell ?
Because velocity using toml like a config framework and for this reason is in my plugin for Velocity config.toml

## How change lang ?
Replace en_US on de_DE, ja_JP, cs_CZ or another included lang in plugin.
```
  setup:
    prefix: "&8(&6CENSOR-RELOADED&8) &7> &e"
    lang: "en_US"
    bstats: true
```

## How add another private message commands to check ?
Add command with / into node_check_cmd: [/msg, /pm, tell, /r, /w, /mycommand]

## How bypass our websites ?
In node_website_whitelist add your websites.
```
  node_website_whitelist:
    - www.myawesomewebsite.eu
    - https://www.myawesomewebsite.eu
```

## How disable modules of checks ?
Replace from true on false and check was disabled.
```
  node_module:
    checkPrivateCommands: false
    checkRepeatedMessages: true
    checkSwear: true
    checkIPAddress: true
    checkWebSites: true
```

## How block capslock or replace caps message to lower case

If value set on true, sended message with caps will be replaced on lowercase message.
If value set on false, sended message with caps will be blocked and not sended into chat.

```
CensorReloaded:
  setup:
    replace_caps_message_to_lower_case: true
```

# Default recommended settings for config:
This settings is from CensorReloadedBukkit, config.yml

[CensorReloadedBukkit config.yml](https://github.com/EncryptSL/CENSOR-RELOADED-ISSUES/blob/master/bukkit/config.yml)

This settings is from CensorReloadedBungee, config.yml

[CensorReloadedBungee config.yml](https://github.com/EncryptSL/CENSOR-RELOADED-ISSUES/blob/master/bungee/config.yml)

This settings is from CensorReloadedVelocity, config.toml

[CensorReloadedVelocity config.toml](https://github.com/EncryptSL/CENSOR-RELOADED-ISSUES/blob/master/velocity/config.yml)





