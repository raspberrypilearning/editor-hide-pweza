## Hide from the boat

Tell the player how to stay safe from the boat.

You're still working on the **pweza sprite**.

![pweza sprite](images/pweza-sprite.png){:width="100px"}

Make Pweza tell the player to hide from the boat, after the search starts.

```blocks3
when green flag clicked
set [camouflage v] to (0)
go to x: (-189) y: (-116)
switch costume to (sad v)
say [My home is full of rubbish!] for (2) seconds
say [Help me find a new home.] for (2) seconds
switch backdrop to (reef v)
broadcast (search for home v)
+say [Hide from the boat!] for (2) seconds
```

## Now run your code

Click the **Green Flag** and check that Pweza says Hide from the boat!, then stay on a rock until Pweza fades to check that the boat's light passes over without spotting Pweza.

![The boat's light passes over Pweza on a rock.](images/step_15.gif){:width="450px"}
