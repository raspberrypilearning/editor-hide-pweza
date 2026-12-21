## Spotted by the boat

The boat has a light.

Make the boat spot Pweza when the light touches Pweza.

## Step 1

Click on the **pweza sprite**.

![pweza sprite](images/pweza-sprite.png){:width="100px"}

## Step 2

Check whether Pweza is touching the **boat**, at the bottom of the loop.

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
if <(camouflage) < (70)> then
change [camouflage v] by (2)
end
else
if <(camouflage) > (0)> then
change [camouflage v] by (-10)
end
end
set [ghost v] effect to (camouflage)
+if <touching (boat v)?> then
+end
end
```

## Step 3

Make Pweza look surprised and say something.

```blocks3
if <touching (boat v)?> then
+switch costume to (surprise v)
+say [Oh no, spotted!] for (3) seconds
end
```

## Step 4

Only spot Pweza while the camouflage is less than `70`{:class="block3operators"}.

```blocks3
if <<touching (boat v)?> and <(camouflage) < (70)>> then
switch costume to (surprise v)
say [Oh no, spotted!] for (3) seconds
end
```

## Now run your code

Click the **Green Flag** and move Pweza under the boat's light to check that Pweza switches to the surprise costume and says Oh no, spotted!

![Pweza switches to the surprise costume under the boat's light.](images/step12.png){:width="450px"}
