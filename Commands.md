# Auto Mounting
| Alias | Description
|-----------------| ------------
`wconfig havevault (true|false)` | Configure if you should use MOUNT or VAULT
`va` | Toggle automounting
`va <mount>` | Set your mount and enable automounting

# Do Queue
| Function      | Alias  | Parameters | Description
| ------------- |-----------------| ------------| --- |
`wsys.dofreeadd` | `dofree <action>` | string action; optional bool silent | FIFO queue an action that does not use balance or equilibrium
`wsys.dofreefirst` | | string action; optional bool silent | LIFO queue an action that does not use balance or equilibrium
`wsys.dofreeremove` | | int n | Remove item n from the dofree queue
`wsys.dofreeremove` | | int n | Remove item n from the dofree queue
`wsys.dofreeclear` | | | Clear the dofree queue
`wsys.doadd` | `do <action>` | string action; option int priority; optional bool silent | FIFO (with priority) queue an action that uses either balance or equilibrium
`wsys.dofirst` | | string action; option int priority; optional bool silent | LIFO (with priority) queue an action that uses either balance or equilibrium
`wsys.dolist` | |  | Display the current elements in the do queue
`wsys.undo` | | option bool lifo; optional int low; optional int high | Remove one element from the do queue
`wsys.undoall` | | option bool lifo; optional int low; optional int high | Remove all elements from the do queue

The do queue acts as a priority queue, with the default (low) priority being 25, while 1 should be the highest priority. Elements can be added first-in-first-out (wsys.doadd) or last-in-first-out (wsys.dofirst), but this will only have effect when dealing with equal priority. When priority is not equal, the higher priority (closer to 1) will always execute before a lower priority command. If you don't care about using the optional priorities, just set them to nil (or exclude them) when calling the functions, and the defaults will be used.

For example, if you do the following:
* doadd( "action 1" )
* doadd( "action 2" )
* dofirst( "action 3" )

The result is:

1. action 3 (25)
2. action 1 (25)
3. action 2 (25)

With priorities:
* doadd( "action 1", 25 )
* doadd( "action 2", 20 )
* doadd( "action 3", 20 )
* dofirst( "action 4", 25 )

You get:

1. action 2 (20)
2. action 3 (20)
3. action 4 (25)
4. action 1 (25)