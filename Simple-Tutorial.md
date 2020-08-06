# Welcome to the CENSOR-RELOADED-ISSUES wiki!

Simpletutorial for blocking bad words.

Example: You can block word -> fuck
Here is regex: ```\b(f+(\W|\d|_)*u+(\W|\d|_)*c+(\W|\d|_)*k)```
And this regex you can save into blockedwords.txt in folder with plugins.

Recommended settings for Config:

```
CensorReloaded:
  setup:
    prefix: '&5CENSOR-RELOADED &3> &c'
    lang: en_US
    bstats: true
  node_module:
    pmCheck: true
    ip: true
    spam: true
    adw: true
    bad: true
  filters:
    capssens: 15
    adw_rgx:
   - ^(.* + \W|\d|_|.*|)?(www\.)?[-a-zA-Z0-9@:%._\+~#=]{2,256}\.[a-z]{2,6}\b([-a-zA-Z0-9@:%_\+.~#?&//=]*)+(
      .*)?$
    ip_rgx: ^(.* + \W|\d|_|.*)?\d{1,3}(\W|\d|\_|.*|)(\#|\.|\,\_\-\ \ \W|\d|\_|.*|)\d{1,3}(\W|\d|\_|.*|)(\#|\.|\,\_\-\
      \ \W|\d|\_|.*|)\d{1,3}(\W|\d|\_|.*|)(\#|\.|\,\_\-\ \ \W|\d|\_|.*|)\d{1,3}(\W|\d\_|.*)?$
```

