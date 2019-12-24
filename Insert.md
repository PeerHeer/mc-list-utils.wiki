# Using a static index
## Usage
Inserting into a list can be done using the `data modify` command, which is built-in and **not** used by Dynamic Lists. For dynamic uses, you can use `data modify storage|block|entity <identifier> <path> insert <index> from storage|block|entity <identifier> <path>`. **Note that the index is _not_ dynamic in this case!**

## Errors
Errors that display when executing the command from chat.

| Error | Message |
| ----- | ------- |
| Invalid type | `Nothing changed, the specified properties already have these values` |
| Not a list | `Expected list, got: <value>` |
| Index out of bounds | `Invalid list index: <index>`|

## Return values
Values that are returned using `execute store result`.

| Value | Meaning |
| ----- | ----- |
| `0` | Failure |
| `>=1` | Amount of lists modified |

## Example
Take the example list `ExampleList: ["abc", "Hello World!", "abc", "def"]` in the `dynalist:examples` storage. We want to insert the string "hihixd" into it at index 2:

```mcfunction
data modify storage dynalist:examples ExampleList insert 2 value "hihixd"
```
This will result in the list `ExampleList: ["abc", "Hello World!", "hihixd", "abc", "def"]`.

# Using a dynamic index
TBD

# External links
* [`data` command on the Minecraft wiki](https://minecraft.gamepedia.com/Commands/data)