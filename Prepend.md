# Usage
Prepending to a list can be done using the `data modify` command, which is built-in and **not** used by Dynamic NBT Lists. For dynamic uses, you can use `data modify storage|block|entity <identifier> <path> prepend from storage|block|entity <identifier> <path>`.

# Example
In the following example, we'll be prepending the `CustomName` of the executing entity `@s` to a list of strings `List.String` in the `examples:list` storage:

```mcfunction
data modify storage examples:list List.String prepend from entity @s CustomName
```

# Errors
Errors that display when executing the command from chat.

| Error | Message |
| ----- | ------- |
| Invalid type | `Nothing changed, the specified properties already have these values` |
| Not a list | `Expected list, got: <value>` |

# Return values
Values that are returned using `execute store result`.

| Value | Meaning |
| ----- | ----- |
| `0` | Failure |
| `>=1` | Amount of lists modified |

# External links
* [`data` command on the Minecraft wiki](https://minecraft.gamepedia.com/Commands/data)