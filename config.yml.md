# Recommended settings for config.yml:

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

