Server Rules are configs for Linkie for a server. You need `ADMINISTRATOR` permission to perform any of these actions, as these can be potentially harmful.

### Setting a value for a server rule.
```
!value set <property> <value>
```

### Getting the current value for a server rule.
```
!value get <property>
```

### Listing all the server rules
```
!value list
```

### List of Server Rules
- `prefix` >> Command Prefix of Linkie, defaulted `!`
- `tricks.prefix` >> Tricks Prefix of Linkie, defaulted `!!`
- `tricks.enabled` >> Whether tricks are enabled, defaulted `true`
- `eval.enabled` >> Whether eval is enabled, defaulted `true`
- `mappings.whitelist` >> Whether certain mappings are whitelisted, this takes priority against the blacklist. Separate the mappings namespace with a comma.
- `mappings.blacklist` >> Whether certain mappings are blacklisted, this has no effect if whitelist is set. Separate the mappings namespace with a comma.

### List of mappings namespaces
- yarn
- mojang
- mojang_srg
- mojang_hashed
- mcp
- plasma
- yarrn
- legacy_yarn