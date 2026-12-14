## Find the new home

The search ends when Pweza reaches the right side of the stage.

You're still working on the **pweza sprite**.

![pweza sprite](images/pweza-sprite.png){:width="100px"}

## Step 1

Stop the loop when Pweza's `x position`{:class="block3motion"} is greater than `180`.

```blocks3
when I receive [search for home v]
switch costume to (move1 v)
repeat until <(x position) > (180)>
if <key (right arrow v) pressed?> then
start sound (Plunge v)
change x by (15)
switch costume to (move2 v)
wait (0.1) seconds
switch costume to (move3 v)
wait (0.1) seconds
switch costume to (move2 v)
wait (0.1) seconds
end
if <key (left arrow v) pressed?> then
start sound (Plunge v)
change x by (-15)
switch costume to (move2 v)
wait (0.1) seconds
switch costume to (move3 v)
wait (0.1) seconds
switch costume to (move2 v)
wait (0.1) seconds
end
end
```

## Step 2

Switch to the **new home** backdrop after the loop.

```blocks3
when I receive [search for home v]
switch costume to (move1 v)
repeat until <(x position) > (180)>
if <key (right arrow v) pressed?> then
start sound (Plunge v)
change x by (15)
switch costume to (move2 v)
wait (0.1) seconds
switch costume to (move3 v)
wait (0.1) seconds
switch costume to (move2 v)
wait (0.1) seconds
end
if <key (left arrow v) pressed?> then
start sound (Plunge v)
change x by (-15)
switch costume to (move2 v)
wait (0.1) seconds
switch costume to (move3 v)
wait (0.1) seconds
switch costume to (move2 v)
wait (0.1) seconds
end
end
+switch backdrop to (new home v)
```

## Now run your code

Click the **Green Flag** and move Pweza to the right side of the stage to check that the backdrop changes to the **new home**.

![The backdrop changes to the new home.](images/step_10.gif){:width="450px"}
