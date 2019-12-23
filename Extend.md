## Usage
Extending a list with another list can be done using the `data modify` command, which is built-in and **not** used by Dynamic NBT Lists. For dynamic uses, you can use `data modify <storage|block|entity> <idendifier> <path> append from <storage|block|entity> <identifier> <path>[]` (note the square brackets in the second path!). This works because adding empty square brackets after a path to a list will select all individual elements in that list. All of these elements will thus be appended to the new, extended list.

## Example
In the following example, we'll extend the list of strings `List.String` in the `examples:list` storage with the `Tags` list of the executing entity `@s`:

`data modify storage examples:list List.String append from entity @s Tags[]`

## Notes
* Extending a list will fail if both lists have different types associated with them.

## External links
* [`data` command on the Minecraft wiki](https://minecraft.gamepedia.com/Commands/data)