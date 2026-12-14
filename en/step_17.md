## Add a home sound

A sound plays when Pweza finds the new home.

You're still working on the **pweza sprite**.

![pweza sprite](images/pweza-sprite.png){:width="100px"}

## Step 1

Open the **Sounds** tab.

![The Sounds tab in Scratch.](images/sounds-tab.png){:width="450px"}

## Step 2

Click **Choose a Sound**, then pick a sound you like.

![The Choose a Sound button.](images/sound-choose.png){:width="250px"}

## Step 3

Open the **Code** tab.

![The Code tab in Scratch.](images/code-tab.png){:width="450px"}

## Step 4

Play your sound just before the backdrop switches.

```blocks3
when I receive [search for home v]
go to x: (-189) y: (-116)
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
if <<touching (boat v)?> and <(camouflage) < (70)>> then
start sound (Disconnect v)
switch costume to (surprise v)
say [Oh no, spotted!] for (3) seconds
broadcast (search for home v)
end
end
+start sound (Collect v)
switch backdrop to (new home v)
```

## Now run your code

Click the **Green Flag** and move Pweza to the home on the reef to check that your sound plays.
