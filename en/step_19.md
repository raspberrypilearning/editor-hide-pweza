## Switch to the new home

End the search when Pweza reaches the home on the reef.

You're still working on the **pweza sprite**.

![pweza sprite](images/pweza-sprite.png){:width="100px"}

Take Pweza into the **new home** when the search ends.

```blocks3
when I receive [search for home v]
go to x: (-189) y: (-140)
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
end
start sound (Collect v)
+switch backdrop to (new home v)
```

## Now run your code

Click the **Green Flag** and move Pweza to the home on the reef to check that the backdrop changes to the **new home**.

![The backdrop changes to the new home.](images/step_19.png){:width="450px"}
