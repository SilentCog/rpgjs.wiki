##Command
A **command** is an entire string sent to the `play()` function.  Typically, a **command** consists of an **action** followed by a string.

##Action
An **action** is the first word in a **command**.  Typically, it's a very, but in all cases it is the operative part of the command.  For example - "*move* north", "*open* door", "*inspect*".  Actions come in two varieties: **Basic actions** and **frame actions**.

###Basic Action
A **basic action** is one of the **actions** built-in to the API, available game-wide.  Examples of **basic actions** are *move*, *pickup*, *inspect*.

###Frame Action
A **frame action** is a custom action that has been programmed into a specific frame.

##Frame
A **frame** is a single position or point in your game.  The easiest way to think of **frames** is as rooms, but there is no limit to the ways they can be used.