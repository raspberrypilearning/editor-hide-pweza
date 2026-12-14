## Back to the start

Pweza goes back to the start after being spotted.

You're still working on the **pweza sprite**.

![pweza sprite](images/pweza-sprite.png){:width="100px"}

## Step 1

Start the search again with a `broadcast`{:class="block3events"} block set to `search for home`{:class="block3events"}.

```blocks3
if <touching (boat v)?> then
switch costume to (surprise v)
say [Oh no, spotted!] for (3) seconds
+broadcast (search for home v)
end
```

## Step 2

Move Pweza back to the start at the top of the script.

```blocks3
when I receive [search for home v]
+go to x: (-189) y: (-116)
switch costume to (move1 v)
set [camouflage v] to (0)
repeat until <touching color [#b4463e]?>
if <key (right arrow v) pressed?> then
set [camouflage v] to (0)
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
set [camouflage v] to (0)
start sound (Plunge v)
change x by (-15)
switch costume to (move2 v)
wait (0.1) seconds
switch costume to (move3 v)
wait (0.1) seconds
switch costume to (move2 v)
wait (0.1) seconds
end
if <<touching color [#8e6aa6]?> and <(camouflage) < (70)>> then
change [camouflage v] by (2)
end
set [ghost v] effect to (camouflage)
if <touching (boat v)?> then
switch costume to (surprise v)
say [Oh no, spotted!] for (3) seconds
broadcast (search for home v)
end
end
```

## Now run your code

Click the **Green Flag** and move Pweza under the boat's light to check that Pweza goes back to the start.

![Pweza goes back to the start after being spotted.](images/step_12.gif){:width="450px"}
