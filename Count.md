# Description
The `dynalist:count` function checks how many times an element occurs in a list.

# Usage
Input is given using the `dynalist:in` storage:

| Field | Meaning |
| ----- | ----- |
| `List` | The list that could contain the element. |
| `Data` | The element that could occur in the list. |

After defining the input, run the function `dynalist:count`.

### Comparison functions
Various comparison functions can be used to match elements. For more about comparison functions, see the [Comparison Functions](https://github.com/PeerHeer/dynamic-nbt-lists/wiki/Comparison%20Functions) page.


# Errors
Errors that display when executing the `dynalist:count` function as a player in debug mode.

| Error | Message |
| ----- | ------- |
| TBD | TBD |

# Return values
### Success
The success of the operation is stored in the `$dynalist.success dynalist.out` score. This score is `1` on success and `0` otherwise.

### Result
The result of the operation is stored in the `$dynalist.result dynalist.out` score. The result is equal to the amount of times the element occurred in the list.

# Example
Take the example list `ExampleList: ["abc", "Hello World!", "abc", "def"]` in the `dynalist:examples` storage. We want to find out how many times it contains `"abc"`:

```mcfunction
# Add List to the input.
data modify storage dynalist:in List set from storage dynalist:examples ExampleList
# Add Data to the input.
data modify storage dynalist:in Data set value "abc"
# Call the function.
function dynalist:count
```
This will return a result of `2` in the `$dynalist.result dynalist.out` score, since the list contains the string `"abc"` two times.