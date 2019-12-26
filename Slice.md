# Description
The `dynalist:slice` returns a slice of a list.

# Usage
Input is given using the `dynalist:in` storage:

| Field | Meaning |
| ----- | ----- |
| `List` | The list that needs to be sliced. |

Additionally, the smallest index (inclusive) should be put in the `$dynalist.index.first dynalist.in` score (defaults to 0). The largest index (exclusive) should be put in the `$dynalist.index.last dynalist.in` score (defaults to the length of the list). Negative indices will have the same behavior as using them in a static context.

After defining the input, run the function `dynalist:slice`.

# Errors
Errors that display when executing the `dynalist:slice` function as a player in debug mode.

| Error | Message |
| ----- | ------- |
| TBD | TBD |

# Return values
### Success
The success of the operation is stored in the `$dynalist.success dynalist.out` score. This score is `1` on success and `0` otherwise.

### Result
The result of the operation is stored inside the `List` field in the `dynalist:out` storage and contains the slice of the original list.

# Example
Take the example list `ExampleList: ["foo", "Hello World!", "foo", "bar"]` in the `dynalist:examples` storage. We want to slice it from index 1 to 3:

```mcfunction
# Add List to the input.
data modify storage dynalist:in List set from storage dynalist:examples ExampleList
# Add the indices to the input.
scoreboard players set $dynalist.index.first dynalist.in 1
scoreboard players set $dynalist.index.last dynalist.in 3
# Call the function.
function dynalist:slice
```
This would return `["Hello World!", "foo"]` inside the `List` field in the `dynalist:out` storage.