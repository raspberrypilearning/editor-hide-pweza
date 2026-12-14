## Fade on the rocks

Real octopuses can change colour to match the things around them.

This is called camouflage.

The starter project has a `camouflage`{:class="block3variables"} variable ready to use.

Make Pweza fade when Pweza stays on a purple rock.

You're still working on the **pweza sprite**.

![pweza sprite](images/pweza-sprite.png){:width="100px"}

## Step 1

Add an empty `if then`{:class="block3control"} block below the **left arrow** `if then`{:class="block3control"} block.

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
+if <> then
+end
end
```

## Step 2

Add a `touching color`{:class="block3sensing"} block to the gap.

Click on the colour, then use the eyedropper to pick the purple of a rock.

![Using the eyedropper to pick the purple of a rock.](images/eyedropper-rock.gif){:width="450px"}

```blocks3
if <touching color [#8e6aa6]?> then
end
```

## Step 3

Change `camouflage`{:class="block3variables"} by `2` while Pweza touches the rock.

```blocks3
if <touching color [#8e6aa6]?> then
+change [camouflage v] by (2)
end
```

## Step 4

Set the **ghost** effect to `camouflage`{:class="block3variables"}, below the rock `if then`{:class="block3control"} block.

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
if <touching color [#8e6aa6]?> then
change [camouflage v] by (2)
end
+set [ghost v] effect to (camouflage)
end
```

## Now run your code

Click the **Green Flag** and move Pweza onto a purple rock, then stay still to check that Pweza fades.

![Pweza fades on a purple rock.](images/step_7.gif){:width="450px"}
