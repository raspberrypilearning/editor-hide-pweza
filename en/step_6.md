## Add a swimming sound

A sound plays each time Pweza moves.

You're still working on the **pweza sprite**.

![pweza sprite](images/pweza-sprite.png){:width="100px"}

## Step 1

Open the **Sounds** tab.

![The Sounds tab in Scratch.](images/sounds-tab.png){:width="450px"}

## Step 2

Click **Choose a Sound**, then pick a sound you like.

![The Choose a Sound button.](images/sound-choose.png){:width="250px"}

## Step 3

You can edit your sound and cut it shorter using the tools in the **Sounds** tab.

![Editing a sound in the Sounds tab.](images/edit-sound.gif){:width="450px"}

## Step 4

Open the **Code** tab.

![The Code tab in Scratch.](images/code-tab.png){:width="450px"}

## Step 5

Play your sound when Pweza moves right.

```blocks3
if <key (right arrow v) pressed?> then
+start sound (Plunge v)
change x by (15)
switch costume to (move2 v)
wait (0.1) seconds
switch costume to (move3 v)
wait (0.1) seconds
switch costume to (move2 v)
wait (0.1) seconds
end
```

> [!TIP]
>
> The sound here is called Plunge.
>
> Yours will have the name of the sound you chose.

## Step 6

Play it when Pweza moves left as well.

```blocks3
if <key (left arrow v) pressed?> then
+start sound (Plunge v)
change x by (-15)
switch costume to (move2 v)
wait (0.1) seconds
switch costume to (move3 v)
wait (0.1) seconds
switch costume to (move2 v)
wait (0.1) seconds
end
```

## Now run your code

Click the **Green Flag** and press the arrow keys to check that your sound plays as Pweza moves.
