## Animate the swim

Switch between Pweza's three swimming costumes each time Pweza moves.

You're still working on the **pweza sprite**.

![pweza sprite](images/pweza-sprite.png){:width="100px"}

## Step 1

Switch the costumes and pause to animate Pweza swimming right.

```blocks3
if <key (right arrow v) pressed?> then
change x by (15)
+switch costume to (move2 v)
+wait (0.1) seconds
+switch costume to (move3 v)
+wait (0.1) seconds
+switch costume to (move2 v)
+wait (0.1) seconds
end
```

## Step 2

Right-click the first `switch costume`{:class="block3looks"} block and choose **duplicate**.

![Duplicating the switch costume block.](images/duplicate-animate.png){:width="450px"}

## Step 3

Drop the copy at the bottom of the **left arrow** `if then`{:class="block3control"} block.

```blocks3
when I receive [search for home v]
go to x: (-189) y: (-116)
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

![Pweza's costume changes as Pweza moves.](images/step_6.gif){:width="450px"}
