## Swim left

Move Pweza back with the **left arrow** key.

You're still working on the **pweza sprite**.

![pweza sprite](images/pweza-sprite.png){:width="100px"}

## Step 1

Right-click the `if then`{:class="block3control"} block and choose **duplicate**.

Drop the copy below the first `if then`{:class="block3control"} block.

![Duplicating the if then block.](images/duplicate-if.gif){:width="450px"}

## Step 2

Make the copy move Pweza left.

```blocks3
when I receive [search for home v]
go to x: (-189) y: (-116)
switch costume to (move1 v)
repeat until <touching color [#b4463e]?>
if <key (right arrow v) pressed?> then
change x by (15)
end
+if <key (left arrow v) pressed?> then
change x by (-15)
+end
end
```

## Now run your code

Click the **Green Flag** and press the arrow keys to check that Pweza moves left and right.

![Pweza moves left and right.](images/step_5.gif){:width="450px"}
