## Swim left and right

The player uses the arrow keys to move Pweza across the reef to the home.

You're still working on the **pweza sprite**.

![pweza sprite](images/pweza-sprite.png){:width="100px"}

## Step 1

Switch to the move1 costume when Pweza receives `search for home`{:class="block3events"}, so Pweza looks happy on the reef.

```blocks3
+when I receive [search for home v]
+switch costume to (move1 v)
```

## Step 2

Add an empty `if then`{:class="block3control"} block.

```blocks3
when I receive [search for home v]
switch costume to (move1 v)
+if <> then
+end
```

## Step 3

Check whether the **right arrow** key is pressed.

```blocks3
when I receive [search for home v]
switch costume to (move1 v)
if <key (right arrow v) pressed?> then
end
```

## Step 4

Move Pweza `15` steps to the right.

```blocks3
when I receive [search for home v]
switch costume to (move1 v)
if <key (right arrow v) pressed?> then
+change x by (15)
end
```

## Step 5

Right-click the `if then`{:class="block3control"} block and choose **duplicate**.

Drop the copy below the first `if then`{:class="block3control"} block.

![Duplicating the if then block.](images/duplicate-if.gif){:width="450px"}

## Step 6

Change the copy to the **left arrow** key and `-15`.

```blocks3
when I receive [search for home v]
switch costume to (move1 v)
if <key (right arrow v) pressed?> then
change x by (15)
end
+if <key (left arrow v) pressed?> then
change x by (-15)
+end
```

## Step 7

Add a `repeat until`{:class="block3control"} loop around both `if then`{:class="block3control"} blocks, so the keys keep working.

```blocks3
when I receive [search for home v]
switch costume to (move1 v)
+repeat until <>
if <key (right arrow v) pressed?> then
change x by (15)
end
if <key (left arrow v) pressed?> then
change x by (-15)
end
+end
```

## Step 8

Add a `touching color`{:class="block3sensing"} block to the gap in `repeat until`{:class="block3control"}.

Click on the colour, then use the eyedropper to pick the red of the home on the reef.

![Using the eyedropper to pick the red of the home.](images/eyedropper-home.gif){:width="450px"}

```blocks3
when I receive [search for home v]
switch costume to (move1 v)
repeat until <touching color [#b4463e]?>
if <key (right arrow v) pressed?> then
change x by (15)
end
if <key (left arrow v) pressed?> then
change x by (-15)
end
end
```

## Now run your code

Click the **Green Flag** and press the arrow keys to check that Pweza moves left and right, and stops at the home.

![Pweza moves left and right, then stops at the home.](images/step_4.gif){:width="450px"}
