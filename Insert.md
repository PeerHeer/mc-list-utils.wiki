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
## Description
The `dynalist:insert` function inserts an element into a list at a **dynamic** index.

## Usage
Input is given using the `dynalist:in` storage:

| Field | Meaning |
| ----- | ----- |
| `List` | The list to insert an element into. |
| `Data` | The element to insert. |

Additionally, the index should be put in the `$dynalist.index dynalist.in` score. Negative indices will have the same behavior as using them in a static context.

After defining the input, run the function `dynalist:insert`.

## Errors
Errors that display when executing the `dynalist:insert` function as a player in debug mode.

| Error | Message |
| ----- | ------- |
| TBD | TBD |

## Return values
### Success
The success of the operation is stored in the `$dynalist.success dynalist.out` score. This score is `1` on success and `0` otherwise.

### Result
The result of the operation is stored inside the `List` field in the `dynalist:out` storage and contains the list with the inserted element if the operation was successful.

## Example
Take the example list `ExampleList: ["abc", "Hello World!", "abc", "def"]` in the `dynalist:examples` storage. We want to insert the string "hihixd" into it at index 2:

```mcfunction
# Add List to the input.
data modify storage dynalist:in List set from storage dynalist:examples ExampleList
# Add Data to the input.
data modify storage dynalist:in Data set value "hihixd"
# Add the index to the input.
scoreboard players set $dynalist.index dynalist.in 2
# Call the function.
function dynalist:insert
```
This will result in the list `ExampleList: ["abc", "Hello World!", "hihixd", "abc", "def"]`.

# External links
* [`data` command on the Minecraft wiki](https://minecraft.gamepedia.com/Commands/data)