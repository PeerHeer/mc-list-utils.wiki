# Description
The `dynalist:count` function checks how many times an element occurs in a list.

# Usage
Input is given using the `dynalist:in` storage:

| Field | Meaning |
| ----- | ----- |
| `List` | The list that could contain the element. |
| `Data` | The element that could occur in the list. |

After defining the input, run the function `dynalist:count`.

# Example
In the following example, we'll check how many times a list of strings `List.String` in the `examples:list` storage contains the string `"Hello World!"`:

```mcfunction
# Add List to the input.
data modify storage dynalist:in List set from storage examples:list List.String
# Add Data to the input.
data modify storage dynalist:in Data set value "Hello World!"
# Call the function.
function dynalist:count
```

# Errors
Errors that display when executing the `dynalist:contains` function as a player in debug mode.

| Error | Message |
| ----- | ------- |
| TBD | TBD |

# Return values
### Success
The success of the operation is stored in the `$dynalist.success dynalist.out` score. This score is `1` on success and `0` otherwise.

### Result
The result of the operation is stored in the `$dynalist.result dynalist.out` score. The result is equal to the amount of times the element occurred in the list.