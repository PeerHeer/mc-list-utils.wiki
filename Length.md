# Usage
Finding the length of a list can be done with the `data get` command combined with `execute store result`, which is built-in and **not** used by Dynamic Lists. For dynamic uses, you can use `data get storage|block|entity <identifier> <path>`.

# Example
In the following example, we'll find the length of the `List.String` list in the `examples:list` storage and store it in the `length` score with the fake player `$length`:

```mcfunction
execute store result score $length length run data get storage examples:list List.String
```

# Errors
Errors that display when executing the command from chat.

| Error | Message |
| ----- | ------- |
| Element does not exist | `Found no elements matching <element>` |
| Objective does not exist | `Unknown scoreboard objective '<objective'` |

# Return values
Values that are returned using `execute store result|success`.

| Value | Meaning |
| ----- | ----- |
| `0` | Length 0 / Failure |
| `>=1` | Length of the list/compound / Success |

# External links
* [`data` command on the Minecraft wiki](https://minecraft.gamepedia.com/Commands/data)
* [`execute store` command on the Minecraft wiki](https://minecraft.gamepedia.com/Commands/execute#store)