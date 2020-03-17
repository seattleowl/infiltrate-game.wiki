## The Begining

```
########                                          `
#@     #
###### #
$      #
########
```
New tiles:<br>
`#` Wall<br>
`@` Player robot<br>
`$` Endpoint (Get the player here to complete the level)

In JavaScript chunks of code are called functions.<br>
If you've ever used [Scratch](scratch.mit.edu), a function is like a "my block" (and sometimes a regular block).

We can run them like so:

```function_name(parameter1, parameter2)```

A parameter is a value we can pass to the function. It could be text (a string), a number (an integer), or a true or false (boolean).

In Infiltrate we can use the following functions to move our robot (`@`):

#### `player.right(`_`spaces: int`_`)`
_`spaces`_: How many characters right to move


#### `player.left(`_`spaces: int`_`)`
_`spaces`_: How many characters left to move


#### `player.up(`_`spaces: int`_`)`
_`spaces`_: How many characters up to move


#### `player.down(`_`spaces: int`_`)`
_`spaces`_: How many charecters down to move

The `spaces` in between the parentheses means it is a parameter, and the `int` means that you replace it with a whole number.

So to move right 10 spaces we would write:<br>
`player.right(10)`

Finally, press enter twice in a row to run your program, and a third time to continue.
See if you can finish it your self!

[Level 2 -->](https://github.com/seattleowl/infiltrate-game/wiki/Level-2)
