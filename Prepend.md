## Usage
Prepending to a list can be done using the `data modify` command, which is built-in and **not** used by Dynamic NBT Lists. For dynamic uses, you can use `data modify <storage|block|entity> <idendifier> <path> prepend from <storage|block|entity> <identifier> <path>`.

## Example
In the following example, we'll be prepending the `CustomName` of the executing entity `@s` to a list of strings `List.String` in the examples:list storage:

`data modify storage examples:list List.String prepend from entity @s CustomName`

# Errors
* Fails if the element to append is not of the same type as all elements in the list.
* Fails if the NBT tag to prepend to is not a list.

# Return values
TBD

## External links
* [`data` command on the Minecraft wiki](https://minecraft.gamepedia.com/Commands/data)