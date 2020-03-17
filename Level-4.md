## Extra protection
```
###########
#@   |    #
######### #
# | | |   #
#$#########
```

This one has more doors, and therefor let us simplify our code.<br>
Instead of writing:
```
let door = level.get(tile.door)[0]
door.open() 
let door2 = level.get(tile.door)[1]
door2.open()
let door3 = level.get(tile.door)[2]
door3.open()
let door4 = level.get(tile.door)[3]
door4.open()
```

We can write: 

```
level.get(tile.door)[0].open()
level.get(tile.door)[1].open()
level.get(tile.door)[2].open()
level.get(tile.door)[3].open()
```

Simple, yes, but if we ever need to access them again, we would have to write `level.get()` again, and each time it creates another Door object for each one.<br>
So if you can help it, try to call `level.get()` only once for each tile type needed.
Challenge your self to simplify our code farther, and then click the following to see our answer:

<details>
<summary>Challenge answer</summary>

```
let doors = level.get(tile.door)
doors[0].open()
doors[1].open()
doors[2].open()
doors[3].open()
```

</details>

Continue when ready.

[[Level 3 ->|Level 3]]
