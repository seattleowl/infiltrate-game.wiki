## Open Sesame!
```
#############
#@     |    #
########### #
$           #
#############
```
New tiles:<br>
`|` Door

This is where things get complicated, because<br>
we're going to need to hack that door.

But before we do I'm going to go in depth about JavaScript variables and value types.

**If you already know a little JS then please skip to [[Part 2|level-3#part-2]]**

## PART 1
Alright.
First will come variables, then basic value types, and finally objects and arrays.

Think of a variable as a big box that can hold any piece of data. It could be text, or a number, a boolean (true or false), or a list of all of those strung together.<br>
We create them one of two ways, let or const. <br>
`let name = value`<br>
The keyword let is for creating variables that you can change, like so:<br>
`name = new_value`

Whereas constants can be defined with the key word const:<br>
`const name = value`<br>
A constant cannot be changed, and trying to do so will give you an error.
This might be useful for app names or [node modules](https://www.npmjs.com/).

There are five things that can go in a variable:
* Text (a string)
* A number (an int)
* True or false (a boolean)
* A list of any of these (an array)
* Or a more complex object

Let me go over the first three:<br>
`let name = "seattleowl"`<br>
A string. This is a piece of text surrounded by quotes (Double or single), like a how a character speaks in a book.

`let number_of_cats = 2`<br>
A number. It's really just a number typed out.
There's nothing else to say except that they're really cute.

`let can_fly = false`<br>
A boolean. This is either true or false, like yes or no.<br>
Notice the absence of quotes, otherwise it would be a string. 

Now for the object and the array.

`let shopping_list = ["Apples", "Bananas", "Lettuce"]`<br>
An array or list is defined simply though two square brackets with any number of values separated by commas.
You can access and set each item by its index like so: (starting with 0)<br>
`shopping_list[2] = "oranges"`<br>
You can also add new elements by typing:<br>
`shopping_list.push("Soup Broth")`

```
let myself = {
  name: "seattleowl",
  number_of_cats: 2,
  can_fly: false,
  shopping_list: ["Apples", "Bananas", "Lettuce"]
}
```
This ones a bit more complex. Think of an object like a box of multiple boxes, where you can access each box by its name, like so:<br>
`myself.shopping_list.push()`
The boxes can also be functions, as you can see.<br>
It turns out pretty much every thing (except null and undefined, which are literally nothing) acts like an object. Even the `player` is an object.

Whoa, That was a lot.

## PART 2

Alright. To hack a door.<br>
First we're going to need to find it and save it into a variable.

For that we need...

#### _`type[]`_`level.get(`_`type: tile_type`_`)`
_`type`_: The type of tile to search for. All tile types are under the `tile` object

Ok, That first _`type[]`_ means it returns a list (`...[]`) of the type of tiles you passed in (`type`).<br>
Returning something means it compiles to that value, so `level.get(tile.door)` turns into `[Door, Door...]`.

To get a door, you pass in `tile.door` and a player is `tile.player`. Actually the `player` variable is set to level.get(tile.player)[0] at the start of the level.

And, to open a door you can use its `.open()` method. (Another word for function.)

So, to open that door we would write:<br>
```
let door = level.get(tile.door)[0]
door.open()
```
Try to solve it. I bet you can!

[[Level 4 ->|Level 4]]




