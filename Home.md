# Welcome to the CENSOR-RELOADED-ISSUES wiki!

Simpletutorial for blocking bad words.

Example: You can block word -> fuck
Here is regex: ```\b(f+(\W|\d|_)*u+(\W|\d|_)*c+(\W|\d|_)*k)```
And this regex you can save into blockedwords.txt in folder with plugins.

Recommended settings for Config:

```
    
CONFIGURATION:
  PREFIX: '&8[&eCENSOR-RELOADED&8] '
  METRICS:
    enable: true
  UpdateChecker:
    enable: true
  NOTIFY_PROCESS:
    send_warning: '&7ACTION:&eWARN &7Player &e[player] &7tried write &c[word] !'
    send_for_admin: '&7ACTION:&eWARN &7Player &e[player] &7tried write &c[word] !'
  CHAT:
    REPLACE: '****'
    clear_message: '&aChat has been cleared by [player] !'
  AntiSpam:
    enable: true
    time_block: 5
    send_warning: '&cFor write please wait &e[time] &c!'
  PreventCapsLock:
    sensitive: 10
    send_warning: '&cUps.. you write more letters with caps lock &7(&6min: &e[sensitive] &6you write&7: &e[you_write]&7) !'
  WebSite:
    control: true
    send_warning: '&cAdvertisement no allowed on this server !'
    param_rgx:
      - ^(.* + \W|\d|_|.*|)?(www\.)?[-a-zA-Z0-9@:%._\+~#=]{2,256}\.[a-z]{2,6}\b([-a-zA-Z0-9@:%_\+.~#?&//=]*)+( .*)?$
  IP_Adress:
    control: true
    send_warning: '&cIP: Advertisement no allowed on this server !'
    param_rgx: ^(.* + \W|\d|_|.*)?\d{1,3}(\W|\d|\_|.*|)(\#|\.|\,\_\-\ \ \W|\d|\_|.*|)\d{1,3}(\W|\d|\_|.*|)(\#|\.|\,\_\-\ \ \W|\d|\_|.*|)\d{1,3}(\W|\d|\_|.*|)(\#|\.|\,\_\-\ \ \W|\d|\_|.*|)\d{1,3}(\W|\d\_|.*)?$
```

