## Move the boat

A boat moves across the top of the reef while Pweza looks for a home.

## Step 1

Click on the **boat sprite**.

![boat sprite](images/boat-sprite.png){:width="100px"}

## Step 2

Keep the boat out of sight in the old home.

```blocks3
+when green flag clicked
+hide
```

## Step 3

Bring the boat in at the top right when the search starts.

```blocks3
+when I receive [search for home v]
+go to x: (260) y: (170)
+show
```

## Step 4

Make the boat sail across the top of the reef and back, again and again.

```blocks3
when I receive [search for home v]
go to x: (260) y: (170)
show
+forever
glide (pick random (10) to (14)) secs to x: (-280) y: (170)
glide (pick random (10) to (14)) secs to x: (280) y: (170)
+end
```

> [!TIP]
>
> The `pick random`{:class="block3operators"} block makes each trip across the stage take a different time.

## Now run your code

Click the **Green Flag** and check that the boat shows when the backdrop changes to the **reef**, then glides across the top of the stage and back.

![The boat glides across the top of the reef.](images/step_11.gif){:width="450px"}
