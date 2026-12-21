## Reach the new home

End the search when Pweza reaches the home on the reef.

You're still working on the **pweza sprite**.

![pweza sprite](images/pweza-sprite.png){:width="100px"}

Swap the `forever`{:class="block3control"} loop for a `repeat until`{:class="block3control"} loop, so the search ends when Pweza reaches the home.

```blocks3
when I receive [search for home v]
go to x: (-189) y: (-140)
switch costume to (move1 v)
+repeat until <(x position) > (180)>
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
if <<touching (boat v)?> and <(camouflage) < (70)>> then
start sound (Disconnect v)
switch costume to (surprise v)
say [Oh no, spotted!] for (3) seconds
broadcast (search for home v)
end
+end
```

## Now run your code

Click the **Green Flag** and move Pweza to the home on the reef to check that Pweza stops there.

![Pweza stops at the home on the reef.](images/step_17.gif){:width="450px"}
