# Description
The `dynalist:pop` function deletes an element at an index and returns it.

# Usage
Input is given using the `dynalist:in` storage:

| Field | Meaning |
| ----- | ----- |
| `List` | The list to insert an element into. |

Additionally, the index can be put in the `$dynalist.index dynalist.in` score. Negative indices will have the same behavior as using them in a static context. This argument is optional and will default to `-1`.

After defining the input, run the function `dynalist:pop`.

# Errors
Errors that display when executing the `dynalist:pop` function as a player in debug mode.

| Error | Message |
| ----- | ------- |
| TBD | TBD |

# Return values
### Success
The success of the operation is stored in the `$dynalist.success dynalist.out` score. This score is `1` on success and `0` otherwise.

### Result
The result of the operation is stored inside the `List` field in the `dynalist:out` storage and contains the list with the inserted element if the operation was successful. The deleted element can be found inside the `Data` field in the `dynalist:out` storage.

# Example
Take the example list `ExampleList: ["abc", "Hello World!", "abc", "def"]` in the `dynalist:examples` storage. We want to pop the element at index 0:

```mcfunction
# Add List to the input.
data modify storage dynalist:in List set from storage dynalist:examples ExampleList
# Add the index to the input.
scoreboard players set $dynalist.index dynalist.in 0
# Call the function.
function dynalist:pop
```
This will result in the list `["Hello World!", "abc", "def"]` and the deleted element will be `"abc"`.
