## Move the boat

Make a boat move across the top of the reef while Pweza looks for a home.

## Step 1

Click on the **boat sprite**.

![boat sprite](images/boat-sprite.png){:width="100px"}

## Step 2

Open the **Code** tab.

![The Code tab in Scratch.](images/code-tab.png){:width="450px"}

## Step 3

Bring the boat in at the top right when the search starts.

```blocks3
+when I receive [search for home v]
+go to x: (280) y: (170)
+go to [front v] layer
+show
```

## Step 4

Make the boat sail across the top of the reef and back, again and again.

```blocks3
when I receive [search for home v]
go to x: (280) y: (170)
go to [front v] layer
show
+forever
glide (12) secs to x: (-280) y: (170)
glide (12) secs to x: (280) y: (170)
+end
```

## Step 5

Make each trip across the reef take a different time.

```blocks3
when I receive [search for home v]
go to x: (280) y: (170)
go to [front v] layer
show
forever
glide (pick random (10) to (14)) secs to x: (-280) y: (170)
glide (pick random (10) to (14)) secs to x: (280) y: (170)
end
```

## Step 6

Hide the boat at the start.

```blocks3
+when green flag clicked
+hide
```

## Now run your code

Click the **Green Flag** and check that the boat shows when the backdrop changes to the **reef**, then glides across the top of the stage and back.

![The boat glides across the top of the reef.](images/step_12.png){:width="450px"}
