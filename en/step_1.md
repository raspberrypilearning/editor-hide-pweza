## Meet Pweza

Pweza the octopus needs a new home.

The starter project is open beside these instructions, with the pweza and boat sprites and three backdrops ready to use.

## Step 1

Click on the **pweza sprite**.

![pweza sprite](images/pweza-sprite.png){:width="100px"}

## Step 2

Move Pweza to the bottom left of the stage when the **Green Flag** is clicked.

```blocks3
+when green flag clicked
+go to x: (-200) y: (-135)
```

## Step 3

Make Pweza say two things, one after the other.

```blocks3
when green flag clicked
go to x: (-200) y: (-135)
+say [My home is full of rubbish!] for (2) seconds
+say [Help me find a new home.] for (2) seconds
```

> [!TIP]
>
> Write your own words in the `say`{:class="block3looks"} blocks.

## Now run your code

Click the **Green Flag** and check that Pweza says both lines.

![Pweza says My home is full of rubbish! then Help me find a new home.](images/step_1.gif){:width="450px"}
