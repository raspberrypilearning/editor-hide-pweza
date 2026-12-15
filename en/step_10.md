## Show Pweza again

Pweza stays faded after moving off the rock.

You're still working on the **pweza sprite**.

![pweza sprite](images/pweza-sprite.png){:width="100px"}

## Step 1

Make Pweza show again when Pweza moves right.

```blocks3
if <key (right arrow v) pressed?> then
+set [camouflage v] to (0)
start sound (Plunge v)
change x by (15)
switch costume to (move2 v)
wait (0.1) seconds
switch costume to (move3 v)
wait (0.1) seconds
switch costume to (move2 v)
wait (0.1) seconds
end
```

## Step 2

Make the same change when Pweza moves left.

```blocks3
if <key (left arrow v) pressed?> then
+set [camouflage v] to (0)
start sound (Plunge v)
change x by (-15)
switch costume to (move2 v)
wait (0.1) seconds
switch costume to (move3 v)
wait (0.1) seconds
switch costume to (move2 v)
wait (0.1) seconds
end
```

## Now run your code

Click the **Green Flag** and stay on a rock until Pweza fades, then press an arrow key to check that Pweza shows again.

![Pweza fades on a rock, then shows again when moving.](images/step_10.gif){:width="450px"}
