## Meet Pweza

Pweza the octopus needs a new home.

The starter project is open beside these instructions, with the pweza and boat sprites and three backdrops ready to use.

## Step 1

Click on the **pweza sprite**.

![pweza sprite](images/pweza-sprite.png){:width="100px"}

## Step 2

Pweza already moves to the bottom left of the stage when the **Green Flag** is clicked.

Switch to the sad costume, so Pweza looks sad in the old home.

```blocks3
when green flag clicked
go to x: (-189) y: (-116)
+switch costume to (sad v)
```

## Step 3

Make Pweza introduce the game.

```blocks3
when green flag clicked
go to x: (-189) y: (-116)
switch costume to (sad v)
+say [My home is full of rubbish!] for (2) seconds
+say [Help me find a new home.] for (2) seconds
```

> [!TIP]
>
> Write your own words in the `say`{:class="block3looks"} blocks.

## Now run your code

Click the **Green Flag** and check that Pweza switches to the sad costume and says both lines.

![Pweza says My home is full of rubbish! then Help me find a new home.](images/step_1.gif){:width="450px"}
