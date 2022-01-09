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

# Default recommended settings for config:
This settings is from CensorReloadedBukkit, config.yml
```
CensorReloaded:
  setup:
    prefix: "&8(&6CENSOR-RELOADED&8) &7> &e"
    lang: "en_US"
    bstats: true
  node_check_cmd: [/msg, /pm, /tell, /r, /w]
  node_website_whitelist:
    - www.example.com
    - https://www.example.com
    - http://www.exmaple.com
  node_module:
    checkPrivateCommands: true
    checkRepeatedMessages: true
    checkSwear: true
    checkIPAddress: true
    checkWebSites: true
  click_actions:
    show_component: "&4PUNISH &c=> &4[command]"
    swear:
      punish: "/mute [player] 5m You are more toxic guy, chill !"
    ip_address:
      punish: "/ban [player] 3d This server not allowing sending ip address !"
    websites:
      punish: "/ban [player] 3d This server not allowing sending websites !"
  filters:
    message_percentage_similarity: 80
    caps_sensitive: 15
    websites_rgx:
      - (http\:\/\/|https\:\/\/)?([a-z0-9\-\s\.\W\s\S\_]*\.)+[a-z0-9\s][a-z0-9\-\s\.]*
      - ^(.* + \W|\d|_|.*|)?(www\.)?[-a-zA-Z0-9@:%._\+~#=]{2,256}\.[a-z]{2,6}\b([-a-zA-Z0-9@:%_\+.~#?&//=]*)+( .*)?$
      - ([a-z\_\S]*[\#\.\$\@\!|,|\_|\€]+(\w{2,4}))
    ip_address_rgx: '\d{1,3}[.|#|,]?\d{1,3}?[.|#|,]\d{1,3}[.|#|,]\d{1,3}|[:]\d{1,5}'
```

This settings is from CensorReloadedBungee, config.yml
```

CensorReloaded:
  setup:
    prefix: "&8(&6CENSOR-RELOADED&8) &7> &e"
    lang: "en_US"
    bstats: true
  node_check_cmd: [/msg, /pm, /tell, /r, /w]
  node_website_whitelist:
    - www.example.com
    - https://www.example.com
    - http://www.exmaple.com
  node_module:
    checkPrivateCommands: true
    checkRepeatedMessages: true
    checkSwear: true
    checkIPAddress: true
    checkWebSites: true
  click_actions:
    show_component: "&4PUNISH &c=> &4[command]"
    swear:
      punish: "/mute [player] 5m You are more toxic guy, chill !"
    ip_address:
      punish: "/ban [player] 3d This server not allowing sending ip address !"
    websites:
      punish: "/ban [player] 3d This server not allowing sending websites !"
  filters:
    message_percentage_similarity: 80
    time_between_messages: 5000
    caps_sensitive: 15
    websites_rgx:
      - (http\:\/\/|https\:\/\/)?([a-z0-9\-\s\.\W\s\S\_]*\.)+[a-z0-9\s][a-z0-9\-\s\.]*
      - ^(.* + \W|\d|_|.*|)?(www\.)?[-a-zA-Z0-9@:%._\+~#=]{2,256}\.[a-z]{2,6}\b([-a-zA-Z0-9@:%_\+.~#?&//=]*)+( .*)?$
      - ([a-z\_\S]*[\#\.\$\@\!|,|\_|\€]+(\w{2,4}))
    ip_address_rgx: '\d{1,3}[.|#|,]?\d{1,3}?[.|#|,]\d{1,3}[.|#|,]\d{1,3}|[:]\d{1,5}'
```

This settings is from CensorReloadedVelocity, config.toml
```
[CensorReloaded]
  node_check_cmd = [ "/msg", "/pm", "/tell", "/r", "/w" ]
  node_website_whitelist = [
    "www.example.com",
    "https://www.example.com",
    "http://www.exmaple.com"
  ]

[setup]
    prefix = "&8(&6CENSOR-RELOADED&8) &7> &e"
    lang = "en_US"
    bstats = true

[node_module]
    checkPrivateCommands = true
    checkRepeatedMessages = true
    checkSwear = true
    checkIPAddress = true
    checkWebSites = true

[click_actions]
    show_component = "&4PUNISH &c=> &4[command]"

[click_actions.swear]
    punish = "/mute [player] 5m You are more toxic guy, chill !"

[click_actions.ip_address]
    punish = "/ban [player] 3d This server not allowing sending ip address !"

[click_actions.websites]
    punish = "/ban [player] 3d This server not allowing sending websites !"

[filters]
  message_percentage_similarity = 80
    caps_sensitive = 15
    websites_rgx = [
      "(http\\:\\/\\/|https\\:\\/\\/)?([a-z0-9\\-\\s\\.\\W\\s\\S\\_]*\\.)+[a-z0-9\\s][a-z0-9\\-\\s\\.]*",
      "^(.* + \\W|\\d|_|.*|)?(www\\.)?[-a-zA-Z0-9@:%._\\+~#=]{2,256}\\.[a-z]{2,6}\\b([-a-zA-Z0-9@:%_\\+.~#?&//=]*)+( .*)?$",
      "([a-z\\_\\S]*[\\#\\.\\$\\@\\!|,|\\_|\\€]+(\\w{2,4}))"
    ]
    ip_address_rgx = "\\d{1,3}[.|#|,]?\\d{1,3}?[.|#|,]\\d{1,3}[.|#|,]\\d{1,3}|[:]\\d{1,5}"
```






