## Fade on the rocks

Real octopuses can change colour to match the things around them.

This is called camouflage.

Make Pweza fade when Pweza stays on a purple rock.

You're still working on the **pweza sprite**.

![pweza sprite](images/pweza-sprite.png){:width="100px"}

## Step 1

Open **Variables**, then click **Make a Variable**.

![The Make a Variable button in Scratch.](images/make-a-variable.png){:width="250px"}

## Step 2

Name the variable `camouflage`{:class="block3variables"}.

Select **For all sprites**, then click **OK**.

![The New Variable window with camouflage typed in.](images/camouflage-variable.png){:width="250px"}

## Step 3

Add an empty `if then`{:class="block3control"} block below the **left arrow** `if then`{:class="block3control"} block.

```blocks3
when I receive [search for home v]
go to x: (-200) y: (-135)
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
+if <> then
+end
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

## Step 4

Add a `touching color`{:class="block3sensing"} block to the gap.

Click on the colour, then use the eyedropper to pick the purple of a rock.

![Using the eyedropper to pick a colour.](images/eyedropper.gif){:width="450px"}

```blocks3
if <touching color [#8e6aa6]?> then
end
```

## Step 5

Change `camouflage`{:class="block3variables"} by `2` while Pweza touches the rock.

```blocks3
if <touching color [#8e6aa6]?> then
+change [camouflage v] by (2)
end
```

## Step 6

Set the **ghost** effect to `camouflage`{:class="block3variables"}, below the rock `if then`{:class="block3control"} block.

```blocks3
when I receive [search for home v]
go to x: (-200) y: (-135)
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
if <touching color [#8e6aa6]?> then
change [camouflage v] by (2)
end
+set [ghost v] effect to (camouflage)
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

Click the **Green Flag** and move Pweza onto a purple rock, then stay still to check that Pweza fades.

![Pweza fades on a purple rock.](images/step_16.gif){:width="450px"}
