## Swim right

The player uses the right arrow key to move Pweza across the reef to the home.

You're still working on the **pweza sprite**.

![pweza sprite](images/pweza-sprite.png){:width="100px"}

## Step 1

Make Pweza look happy when the search starts.

```blocks3
+when I receive [search for home v]
+switch costume to (move1 v)
```

## Step 2

Make Pweza check for a key press.

```blocks3
when I receive [search for home v]
switch costume to (move1 v)
+if <> then
+end
```

## Step 3

Check for the **right arrow** key.

```blocks3
when I receive [search for home v]
switch costume to (move1 v)
if <key (right arrow v) pressed?> then
end
```

## Step 4

Make Pweza move right when the key is pressed.

```blocks3
when I receive [search for home v]
switch costume to (move1 v)
if <key (right arrow v) pressed?> then
+change x by (15)
end
```

## Step 5

Keep checking the key, so Pweza can move more than once.

```blocks3
when I receive [search for home v]
switch costume to (move1 v)
+repeat until <>
if <key (right arrow v) pressed?> then
change x by (15)
end
+end
```

## Step 6

Stop checking when Pweza reaches the home.

Click on the colour, then use the eyedropper to pick the red of the home on the reef.

![Using the eyedropper to pick the red of the home.](images/eyedropper-home.gif){:width="450px"}

```blocks3
when I receive [search for home v]
switch costume to (move1 v)
repeat until <touching color [#b4463e]?>
if <key (right arrow v) pressed?> then
change x by (15)
end
end
```

## Now run your code

Click the **Green Flag** and press the right arrow key to check that Pweza moves right and stops at the home.

![Pweza moves right, then stops at the home.](images/step_4.gif){:width="450px"}
