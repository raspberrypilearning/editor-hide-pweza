## Show Pweza again

Pweza stays faded after moving off the rock.

You're still working on the **pweza sprite**.

![pweza sprite](images/pweza-sprite.png){:width="100px"}

## Step 1

Swap the rock `if then`{:class="block3control"} block for an `if then else`{:class="block3control"} block, with the same blocks inside.

```blocks3
when I receive [search for home v]
switch costume to (move1 v)
repeat until <touching color [#b4463e]?>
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
+if <touching color [#8e6aa6]?> then
if <(camouflage) < (70)> then
change [camouflage v] by (2)
end
+else
+end
set [ghost v] effect to (camouflage)
end
```

## Step 2

Show Pweza again when Pweza is off the rock.

```blocks3
if <touching color [#8e6aa6]?> then
if <(camouflage) < (70)> then
change [camouflage v] by (2)
end
else
+set [camouflage v] to (0)
end
```

## Now run your code

Click the **Green Flag** and stay on a rock until Pweza fades, then move off the rock to check that Pweza shows again.

![Pweza fades on a rock, then shows again off the rock.](images/step_10.gif){:width="450px"}
