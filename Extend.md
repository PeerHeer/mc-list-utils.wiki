# Usage
Extending a list with another list can be done using the `data modify` command, which is built-in and **not** used by Dynamic Lists. For dynamic uses, you can use `data modify storage|block|entity <identifier> <path> append from storage|block|entity <identifier> <path>[]` (note the square brackets in the second path). This works because adding empty square brackets after a path to a list will select all individual elements in that list. All of these elements will thus be appended to the new, extended list.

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
Take the example lists `ExampleList: ["abc", "Hello World!", "abc", "def"]` and `ExtendList: ["efg", "hij", "klm"]` in the `dynalist:examples` storage. We want to extend `ExampleList` with `ExtendList`:

```mcfunction
data modify storage dynalist:examples ExampleList append from storage dynalist:examples ExtendList[]
```
This will result in the list `ExampleList: ["abc", "Hello World!", "abc", "def", "efg", "hij", "klm"]`.

# External links
* [`data` command on the Minecraft wiki](https://minecraft.gamepedia.com/Commands/data)