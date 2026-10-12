# Commands

ParCool provides some in-game commands.

All commands provided by ParCool start by the word `parcool`.

## Control Skilltree command

### Unlock

```text
/parcool action unlock <players selector> all
```

| Status  |      Value       |
|:-------:|:----------------:|
| Result  | Count of players |
| Success |      Always      |

```text
/parcool action unlock <players selector> <action id>
```

| Status  |      Value       |
|:-------:|:----------------:|
| Result  | Count of players |
| Success |      Always      |

### Lock

```text
/parcool action lock <players selector> all
```

| Status  |      Value       |
|:-------:|:----------------:|
| Result  | Count of players |
| Success |      Always      |

```text
/parcool action lock <players selector> <action id>
```

| Status  |      Value       |
|:-------:|:----------------:|
| Result  | Count of players |
| Success |      Always      |

## Action Status

### Get unlocked

```text
/parcool action status unlocked <player selector> <action id>
```

| Status  |           Value            |
|:-------:|:--------------------------:|
| Result  | `1` if unlocked / else `0` |
| Success |           Always           |

### Get enabled by player

```text
/parcool action status enabled <player selector> <action id>
```

| Status  |           Value           |
|:-------:|:-------------------------:|
| Result  | `1` if enabled / else `0` |
| Success |          Always           |

## Stamina

- Caution
  - Maximum value / recovery are available through attributes
  - These values might be not a little credible, because of its synchronization frequency

### Get value

```text
/parcool stamina get value <player selector>
```

| Status  |         Value         |
|:-------:|:---------------------:|
| Result  | Current stamina value |
| Success |        Always         |

### Get stamina depletion

```text
/parcool stamina get depletion <player selector>
```

| Status  |           Value            |
|:-------:|:--------------------------:|
| Result  | `1` if depleted / else `0` |
| Success |           Always           |
