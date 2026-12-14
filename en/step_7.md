## Swim to the left

The **left arrow** key works the same way, in the other direction.

You're still working on the **pweza sprite**.

![pweza sprite](images/pweza-sprite.png){:width="100px"}

## Step 1

Right-click the `if then`{:class="block3control"} block and choose **duplicate**.

Drop the copy below the first `if then`{:class="block3control"} block, inside the loop.

![Duplicating the if then block.](images/duplicate-if.gif){:width="450px"}

```blocks3
when I receive [search for home v]
switch costume to (move1 v)
repeat until <>
if <key (right arrow v) pressed?> then
change x by (15)
end
+if <key (right arrow v) pressed?> then
change x by (15)
+end
end
```

## Step 2

Change the copy to the **left arrow** key and `-15`.

```blocks3
when I receive [search for home v]
switch costume to (move1 v)
repeat until <>
if <key (right arrow v) pressed?> then
change x by (15)
end
if <key (left arrow v) pressed?> then
change x by (-15)
end
end
```

## Now run your code

Click the **Green Flag** and press the arrow keys to check that Pweza moves left and right.

![Pweza moves left and right.](images/step_7.gif){:width="450px"}
