# Usage
Prepending to a list can be done using the `data modify` command, which is built-in and **not** used by Dynamic NBT Lists. For dynamic uses, you can use `data modify storage|block|entity <identifier> <path> prepend from storage|block|entity <identifier> <path>`.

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

# Example
Take the example list `ExampleList: ["abc", "Hello World!", "abc", "def"]` in the `dynalist:examples` storage. We want to prepend the string "hihixd" to it:

```mcfunction
data modify storage dynalist:examples ExampleList prepend value "hihixd"
```
This will result in the list `ExampleList: ["hihixd", "abc", "Hello World!", "abc", "def"]`.

# External links
* [`data` command on the Minecraft wiki](https://minecraft.gamepedia.com/Commands/data)