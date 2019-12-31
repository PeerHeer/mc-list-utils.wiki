# Usage
Appending to a list can be done using the `data modify` command, which is built-in. For dynamic uses, you can use `data modify storage|block|entity <identifier> <path> append from storage|block|entity <identifier> <path>`.

# Errors
Errors that display when executing the command from chat.

| Error | Message |
| ----- | ------- |
| Invalid type | `Nothing changed, the specified properties already have these values` |
| Not a list | `Expected list, got: <value>` |

# Return values
`execute store result` returns the amount of lists that were modified using this operation.

# Example
Take the example list `ExampleList: ["foo", "Hello World!", "foo", "bar"]` in the `listutils:examples` storage. We want to append the string `"baz"` to it:

```mcfunction
data modify storage listutils:examples ExampleList append value "baz"
```
This will result in the list `ExampleList: ["foo", "Hello World!", "foo", "bar", "baz"]`.

# External links
* [`data` command on the Minecraft wiki](https://minecraft.gamepedia.com/Commands/data)