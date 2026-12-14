## Show Pweza again

Pweza stays faded after moving off the rock.

You're still working on the **pweza sprite**.

![pweza sprite](images/pweza-sprite.png){:width="100px"}

## Step 1

Set `camouflage`{:class="block3variables"} to `0` when Pweza moves right.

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

## Step 3

Set `camouflage`{:class="block3variables"} to `0` at the start of the script too, so Pweza starts each search fully visible.

```blocks3
when I receive [search for home v]
go to x: (-189) y: (-116)
switch costume to (move1 v)
+set [camouflage v] to (0)
repeat until <(x position) > (180)>
if <key (right arrow v) pressed?> then
set [camouflage v] to (0)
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
set [camouflage v] to (0)
start sound (Plunge v)
change x by (-15)
switch costume to (move2 v)
wait (0.1) seconds
switch costume to (move3 v)
wait (0.1) seconds
switch costume to (move2 v)
wait (0.1) seconds
end
if <touching color [#8e6aa6]?> then
change [camouflage v] by (2)
end
set [ghost v] effect to (camouflage)
if <touching (boat v)?> then
start sound (Disconnect v)
switch costume to (surprise v)
say [Oh no, spotted!] for (3) seconds
broadcast (search for home v)
end
end
start sound (Collect v)
switch backdrop to (new home v)
```

## Now run your code

Click the **Green Flag** and stay on a rock until Pweza fades, then press an arrow key to check that Pweza shows again.

![Pweza fades on a rock, then shows again when moving.](images/step_18.gif){:width="450px"}
