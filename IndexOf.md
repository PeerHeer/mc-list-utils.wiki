# Description
The `dynalist:index_of` function finds the **last** index where the element at that index is equal to the input element.

# Usage
Input is given using the `dynalist:in` storage:

| Field | Meaning |
| ----- | ----- |
| `List` | The list that contains the element. |
| `Data` | The element that is at the index to find. |

After defining the input, run the function `dynalist:index_of`.

## Comparison functions
Various comparison functions can be used to do this operation. For more about comparison functions, see the [Comparison Functions](https://github.com/PeerHeer/dynamic-nbt-lists/wiki/Comparison%20Functions) page.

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

# Example
Take the example list `ExampleList: ["abc", "Hello World!", "abc", "def"]` in the `dynalist:examples` storage. We want to find the index of the element that is equal to `"abc"`:

```mcfunction
# Add List to the input.
data modify storage dynalist:in List set from storage dynalist:examples ExampleList
# Add Data to the input.
data modify storage dynalist:in Data set value "abc"
# Call the function.
function dynalist:index_of
```
This would return `2` as the result in `$dynalist.result dynalist.out`, because the last index of `"abc"` is 2.