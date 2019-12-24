# Using a static index
## Usage
Inserting into a list can be done using the `data modify` command, which is built-in and **not** used by Dynamic NBT Lists. For dynamic uses, you can use `data modify storage|block|entity <idendifier> <path> insert <index> from storage|block|entity <identifier> <path>`. **Note that the index is _not_ dynamic in this case!** For dynamic indices, refer to the Insert operation in the Dynamic NBT Lists tab.

## Example
In the following example, we'll inserting the `CustomName` of the executing entity `@s` into a list of strings `List.String` in the examples:list storage at index 2:

`data modify storage examples:list List.String insert 2 from entity @s CustomName`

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

# Using a dynamic index
TBD

# External links
* [`data` command on the Minecraft wiki](https://minecraft.gamepedia.com/Commands/data)