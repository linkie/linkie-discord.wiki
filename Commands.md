Use [https://linkie.shedaniel.me/mappings](https://linkie.shedaniel.me/mappings) if you can, it is way better

## General Commands

- /help **»** Display the link to this page.
- /about **»** Display the link to the source and invite link.

## Misc Commands

- /fabric **»** Display Fabric versions
- /forge **»** Display Forge / MCP versions
- /architectury **»** Display Architectury versions
- /ftbdrama **»** FTB Drama Generator
- /fabricdrama **»** Fabric Drama Generator
- /google **»** Creates a [Let Me Google That](https://letmegooglethat.com/) link

## Mappings Commands

![Mappings Structure](https://i.imgur.com/nrhWI8m.png)

### Query Mappings
- **/yarn » Query Yarn Mappings**
- **/mcp » Query MCP Mappings**
- **/mmi » Query Mojang (Via Intermediary) Mappings**
- **/mms » Query Mojang (Via SRG / MCP) Mappings**
- **/qm » Query Quilt Mappings**
- **/qh » Query Mojang (Via Quilt Hashed) Mappings**

### Translate Mappings

### Namespaces
- y (**Y**arn)
- mm (**M**ojang **M**appings)
- mms (**M**ojang **M**appings **S**rg)
- mcp (**MCP**)

All Types: !**sourcetarget**
- Example: `/ymm` -> Yarn to Mojang Mappings
- `/mcpmm` -> MCP to Mojang

<details>
<summary>Detailed List of Mappings Commands</summary>

Query commands are structured to allow **wildcards** and **class filters**.

To find all fields in a class, you can do:

```
!<command> ClassName.*
```

- /mapping all **»** Query Mappings from any namespaces
- /mapping class **»** Query Classes from any namespaces
- /mapping method **»** Query Methods from any namespaces
- /mapping field **»** Query Fields from any namespaces

##### Yarn -> MCP
- **/ymcp » Translate Yarn Mappings to MCP**

##### MCP -> Yarn
- **/mcpy » Translate MCP Mappings to Yarn**

##### Yarn -> Mojang
- **/ymm » Translate Yarn Mappings to Mojang**

##### Mojang -> Yarn
- **/mmy » Translate Mojang Mappings to Yarn**

##### MCP -> Mojang
- **/mcpmm » Translate MCP Mappings to Mojang**

##### Mojang -> MCP
- **/mmmcp » Translate Mojang Mappings to MCP**
</details>

### Server Rules

More info at https://github.com/shedaniel/linkie-discord/wiki/Server-Rules

### Tricks

- /evaluate **»** Eval script
- /trick **»** Tricks
