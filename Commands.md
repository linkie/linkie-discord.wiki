Linkie Offline? Check the [status page of Linkie](https://stats.uptimerobot.com/LYDWofPEoX/).

## General Commands

- !help / !commands **»** Display the link to this page.
- !about **»** Display the link to the source and invite link.

## Misc Commands

- !fabric **»** Display Fabric versions
- !forge **»** Display Forge / MCP versions
- !arch **»** Display Architectury versions
- !drama / !ftbdrama **»** FTB Drama Generator
- !fdrama / !fabricdrama **»** Fabric Drama Generator
- !allaccesswidener **»** Display the link to Everything Access Widener™
- !google **»** Creates a [Let Me Google That](https://letmegooglethat.com/) link

## Mappings Commands

![Mappings Structure](https://i.imgur.com/nrhWI8m.png)

## Quick Tutorial for Mappings Commands
### Namespaces
- y (**Y**arn)
- mm (**M**ojang **M**appings)
- mms (**M**ojang **M**appings **S**rg)
- mcp (**MCP**)
- ly (**L**egacy **Y**arn)
- qh (**Q**uilt **H**ashed Mojang Mappings)

### Query Mappings
- All Types: !**namespace**
  - Example: `!y render` searches render in Yarn.
- Classes Only: !**namespace**c
  - Example: `!yc MinecraftClient` searches MinecraftClient classes in Yarn.
- Fields Only: !**namespace**f
- Methods Only: !**namespace**m

### Translate Mappings
- All Types: !**sourcetarget**
  - Example: `!ymm` -> Yarn to Mojang Mappings
  - `!mcpmm` -> MCP to Mojang
- Classes Only: !**sourcetarget**c
- Fields Only: !**sourcetarget**f
- Methods Only: !**sourcetarget**m

<details>
<summary>Detailed List of Mappings Commands</summary>

Query commands are structured to allow **wildcards** and **class filters**.

To find all fields in a class, you can do:

```
!<command> ClassName.*
```

- !namespaces **»** List all mappings namespaces
- !mapping **»** Query Mappings from any namespaces
- !c / !class **»** Query Classes from any namespaces
- !m / !method **»** Query Methods from any namespaces
- !f / !field **»** Query Fields from any namespaces

### Yarn
- **!y / !yarn » Query Yarn Mappings**
- !yc / !yarnc **»** Query Yarn Classes
- !ym / !yarnm **»** Query Yarn Methods
- !yf / !yarnf **»** Query Yarn Fields

### MCP
- **!mcp » Query MCP Mappings**
- !mcpc **»** Query MCP Classes
- !mcpm **»** Query MCP Methods
- !mcpf **»** Query MCP Fields

### Mojang
#### Via Intermediary (Fabric)
- **!mm / !mojmap » Query Mojang (Via Intermediary) Mappings**
- !mmc / !mojmapc **»** Query Mojang (Via Intermediary) Classes
- !mmm / !mojmapm **»** Query Mojang (Via Intermediary) Methods
- !mmf / !mojmapf **»** Query Mojang (Via Intermediary) Fields

#### Via SRG / MCP (Forge)
- **!mms / !mojmaps » Query Mojang (Via SRG / MCP) Mappings**
- !mmsc / !mojmapsc **»** Query Mojang (Via SRG / MCP) Classes
- !mmsm / !mojmapsm **»** Query Mojang (Via SRG / MCP) Methods
- !mmsf / !mojmapsf **»** Query Mojang (Via SRG / MCP) Fields

##### Yarn -> MCP
- **!v / !ymcp » Translate Yarn Mappings to MCP**
- !vc / !ymcpc **»** Translate Yarn Classes to MCP
- !vm / !ymcpm **»** Translate Yarn Methods to MCP
- !vf / !ymcpf **»** Translate Yarn Fields to MCP

##### MCP -> Yarn
- **!dv / !mcpy » Translate MCP Mappings to Yarn**
- !dvc / !mcpyc **»** Translate MCP Classes to Yarn
- !dvm / !mcpym **»** Translate MCP Methods to Yarn
- !dvf / !mcpyf **»** Translate MCP Fields to Yarn

##### Yarn -> Mojang
- **!ymm » Translate Yarn Mappings to Mojang**
- !ymmc **»** Translate Yarn Classes to Mojang
- !ymmm **»** Translate Yarn Methods to Mojang
- !ymmf **»** Translate Yarn Fields to Mojang

##### Mojang -> Yarn
- **!mmy » Translate Mojang Mappings to Yarn**
- !mmyc **»** Translate Mojang Classes to Yarn
- !mmym **»** Translate Mojang Methods to Yarn
- !mmyf **»** Translate Mojang Fields to Yarn

##### MCP -> Mojang
- **!mcpmm » Translate MCP Mappings to Mojang**
- !mcpmmc **»** Translate MCP Classes to Mojang
- !mcpmmm **»** Translate MCP Methods to Mojang
- !mcpmmf **»** Translate MCP Fields to Mojang

##### Mojang -> MCP
- **!mmmcp » Translate Mojang Mappings to MCP**
- !mmmcpc **»** Translate Mojang Classes to MCP
- !mmmcpm **»** Translate Mojang Methods to MCP
- !mmmcpf **»** Translate Mojang Fields to MCP

### Legacy Yarn
- **!ly » Query Legacy Yarn Mappings**
- !lyc **»** Query Legacy Yarn Classes
- !lym **»** Query Legacy Yarn Methods
- !lyf **»** Query Legacy Yarn Fields

### Yarrn (Indev)
- **!yarrn » Query Yarrn (Indev) Mappings**
- !yrc **»** Query Yarrn (Indev) Classes
- !yrm **»** Query Yarrn (Indev) Methods
- !yrf **»** Query Yarrn (Indev) Fields

### Plasma
- **!plasma » Query Plasma Mappings**
- !plasmac **»** Query Plasma Classes
- !plasmam **»** Query Plasma Methods
- !plasmaf **»** Query Plasma Fields
</details>

### Server Rules

More info at https://github.com/shedaniel/linkie-discord/wiki/Server-Rules

### Tricks

- !eval **»** Eval script
- !trick **»** Tricks
