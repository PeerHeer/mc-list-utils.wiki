# Description
The `dynalist:data_at` function finds the element at an index.

# Usage
Input is given using the `dynalist:in` storage:

| Field | Meaning |
| ----- | ----- |
| `List` | The list that contains the index. |

Additionally, the index should be put in the `$dynalist.index dynalist.in` score. Negative indices will have the same behavior as using them in a static context.

After defining the input, run the function `dynalist:data_at`.

# Errors
Errors that display when executing the `dynalist:contains` function as a player in debug mode.

| Error | Message |
| ----- | ------- |
| TBD | TBD |

# Return values
### Success
The success of the operation is stored in the `$dynalist.success dynalist.out` score. This score is `1` on success and `0` otherwise.

### Result
The result of the operation is stored inside the `Data` field in the `dynalist:out` storage.

# Example
Take the example list `ExampleList: ["abc", "Hello World!", "abc", "def"]` in the `dynalist:examples` storage. We want to find the element at index 1:

```mcfunction
# Add List to the input.
data modify storage dynalist:in List set from storage dynalist:examples ExampleList
# Add the index to the input.
scoreboard players set $dynalist.index dynalist.in 1
# Call the function.
function dynalist:data_at
```
This would return `"Hello World!"` inside the `Data` field in the `dynalist:out` storage.