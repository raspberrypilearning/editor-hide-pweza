## Fade on the rocks

Make Pweza fade when Pweza stays on a purple rock.

> [!INFO]
>
> Real octopuses can change colour to match the things around them.
>
> This is called camouflage.

The starter project has a `camouflage`{:class="block3variables"} variable ready to use.

You're still working on the **pweza sprite**.

![pweza sprite](images/pweza-sprite.png){:width="100px"}

## Step 1

Add a new check below the **left arrow** check, using an `if then else`{:class="block3control"} block.

```blocks3
when I receive [search for home v]
go to x: (-189) y: (-116)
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
+if <> then
+else
+end
end
```

## Step 2

Check whether Pweza is touching a colour.

```blocks3
if <touching color [#8e6aa6]?> then
else
end
```

## Step 3

Use the colour picker to pick the purple of a rock.

![Using the colour picker to pick the purple of a rock.](images/eyedropper-rock.gif){:width="450px"}

## Step 4

Make the camouflage go up while Pweza is on the rock.

```blocks3
if <touching color [#8e6aa6]?> then
+change [camouflage v] by (2)
else
end
```

## Step 5

Make Pweza fade as the camouflage goes up.

```blocks3
when I receive [search for home v]
go to x: (-189) y: (-116)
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
if <touching color [#8e6aa6]?> then
change [camouflage v] by (2)
else
end
+set [ghost v] effect to (camouflage)
end
```

## Now run your code

Click the **Green Flag** and move Pweza onto a purple rock, then stay still to check that Pweza fades until Pweza disappears.

![Pweza fades on a purple rock until Pweza disappears.](images/step_8.gif){:width="450px"}
