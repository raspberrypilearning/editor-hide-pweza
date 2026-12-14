## Move in

Pweza moves into the new home.

You're still working on the **pweza sprite**.

![pweza sprite](images/pweza-sprite.png){:width="100px"}

## Step 1

Move Pweza to the middle of the stage when the backdrop switches to **new home**.

```blocks3
+when backdrop switches to [new home v]
+go to x: (0) y: (-140)
```

## Step 2

Switch to the move1 costume, then make Pweza say something.

```blocks3
when backdrop switches to [new home v]
go to x: (0) y: (-140)
+switch costume to (move1 v)
+say [My new home!]
```

## Now run your code

Click the **Green Flag** and move Pweza to the right side of the stage to check that Pweza moves into the new home and says My new home!

![Pweza moves into the new home and says My new home!](images/step_10.gif){:width="450px"}
