## Swim to the right

The player uses the arrow keys to move Pweza across the reef.

## Step 1

Click on the **pweza sprite**.

![pweza sprite](images/pweza-sprite.png){:width="100px"}

## Step 2

Switch to the move1 costume when Pweza receives `search for home`{:class="block3events"}, so Pweza looks happy on the reef.

```blocks3
+when I receive [search for home v]
+switch costume to (move1 v)
```

## Step 3

Add a `repeat until`{:class="block3control"} loop.

```blocks3
when I receive [search for home v]
switch costume to (move1 v)
+repeat until <>
+end
```

> [!TIP]
>
> Leave the gap in the `repeat until`{:class="block3control"} block empty.
>
> The loop keeps repeating while the gap is empty.

## Step 4

Add an empty `if then`{:class="block3control"} block inside the loop.

```blocks3
when I receive [search for home v]
switch costume to (move1 v)
repeat until <>
+if <> then
+end
end
```

## Step 5

Check whether the **right arrow** key is pressed.

```blocks3
when I receive [search for home v]
switch costume to (move1 v)
repeat until <>
if <key (right arrow v) pressed?> then
end
end
```

## Step 6

Move Pweza `15` steps to the right.

```blocks3
when I receive [search for home v]
switch costume to (move1 v)
repeat until <>
if <key (right arrow v) pressed?> then
+change x by (15)
end
end
```

## Now run your code

Click the **Green Flag** and press the **right arrow** key to check that Pweza switches to the move1 costume and moves to the right.

![Pweza moves to the right across the reef.](images/step_6.gif){:width="450px"}
