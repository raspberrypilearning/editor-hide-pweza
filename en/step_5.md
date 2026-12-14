## Animate the swim

Pweza has three costumes for swimming.

Switch between them each time Pweza moves.

You're still working on the **pweza sprite**.

![pweza sprite](images/pweza-sprite.png){:width="100px"}

## Step 1

Switch to the move2 costume and wait a short time after Pweza moves right.

```blocks3
if <key (right arrow v) pressed?> then
change x by (15)
+switch costume to (move2 v)
+wait (0.1) seconds
end
```

## Step 2

Add the move3 costume, then move2 again, each with a short wait.

```blocks3
if <key (right arrow v) pressed?> then
change x by (15)
switch costume to (move2 v)
wait (0.1) seconds
+switch costume to (move3 v)
+wait (0.1) seconds
+switch costume to (move2 v)
+wait (0.1) seconds
end
```

> [!TIP]
>
> Try your own order of costumes, or draw a new costume in the **Costumes** tab.

## Step 3

Right-click the first `switch costume`{:class="block3looks"} block and choose **duplicate**.

![Duplicating the switch costume block.](images/duplicate-animate.png){:width="450px"}

## Step 4

Drop the copy at the bottom of the **left arrow** `if then`{:class="block3control"} block.

```blocks3
when I receive [search for home v]
switch costume to (move1 v)
repeat until <touching color [#b4463e]?>
if <key (right arrow v) pressed?> then
change x by (15)
switch costume to (move2 v)
wait (0.1) seconds
switch costume to (move3 v)
wait (0.1) seconds
switch costume to (move2 v)
wait (0.1) seconds
end
if <key (left arrow v) pressed?> then
change x by (-15)
+switch costume to (move2 v)
+wait (0.1) seconds
+switch costume to (move3 v)
+wait (0.1) seconds
+switch costume to (move2 v)
+wait (0.1) seconds
end
end
```

## Now run your code

Click the **Green Flag** and press the arrow keys to check that Pweza's costume changes as Pweza moves.

![Pweza's costume changes as Pweza moves.](images/step_5.gif){:width="450px"}
