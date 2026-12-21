## Swim right

Move Pweza right across the reef with the **right arrow** key.

You're still working on the **pweza sprite**.

![pweza sprite](images/pweza-sprite.png){:width="100px"}

## Step 1

Put Pweza at the start and make Pweza look happy when the search starts.

```blocks3
+when I receive [search for home v]
+go to x: (-189) y: (-140)
+switch costume to (move1 v)
```

## Step 2

Make Pweza check for a key press.

```blocks3
when I receive [search for home v]
go to x: (-189) y: (-140)
switch costume to (move1 v)
+if <> then
+end
```

## Step 3

Check for the **right arrow** key.

```blocks3
when I receive [search for home v]
go to x: (-189) y: (-140)
switch costume to (move1 v)
if <key (right arrow v) pressed?> then
end
```

## Step 4

Make Pweza move right when the key is pressed.

```blocks3
when I receive [search for home v]
go to x: (-189) y: (-140)
switch costume to (move1 v)
if <key (right arrow v) pressed?> then
+change x by (15)
end
```

## Step 5

Keep checking the key, so Pweza can move more than once.

```blocks3
when I receive [search for home v]
go to x: (-189) y: (-140)
switch costume to (move1 v)
+forever
if <key (right arrow v) pressed?> then
change x by (15)
end
+end
```

## Now run your code

Click the **Green Flag** and press the right arrow key to check that Pweza moves right.

![Pweza moves right.](images/step_4.gif){:width="450px"}
