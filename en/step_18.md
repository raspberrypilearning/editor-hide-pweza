## Add a spotted sound

A sound plays when the boat spots Pweza.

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

Play your sound when Pweza is spotted.

```blocks3
if <touching (boat v)?> then
+start sound (Disconnect v)
switch costume to (surprise v)
say [Oh no, spotted!] for (3) seconds
broadcast (search for home v)
end
```

## Now run your code

Click the **Green Flag** and move Pweza under the boat's light to check that your sound plays.
