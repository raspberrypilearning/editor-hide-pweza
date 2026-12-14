## Spotted by the boat

The boat has a light.

Pweza is spotted when the light touches Pweza.

## Step 1

Click on the **pweza sprite**.

![pweza sprite](images/pweza-sprite.png){:width="100px"}

## Step 2

Add an empty `if then`{:class="block3control"} block at the bottom of the loop.

```blocks3
when I receive [search for home v]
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
end
start sound (Collect v)
switch backdrop to (new home v)
```

## Step 3

Check whether Pweza is touching the **boat**.

```blocks3
when I receive [search for home v]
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
if <touching (boat v)?> then
end
end
start sound (Collect v)
switch backdrop to (new home v)
```

## Step 4

Switch to the surprise costume, then make Pweza say something.

```blocks3
if <touching (boat v)?> then
+switch costume to (surprise v)
+say [Oh no, spotted!] for (3) seconds
end
```

## Now run your code

Click the **Green Flag** and move Pweza under the boat's light to check that Pweza switches to the surprise costume and says Oh no, spotted!

![Pweza switches to the surprise costume under the boat's light.](images/step_14.gif){:width="450px"}
