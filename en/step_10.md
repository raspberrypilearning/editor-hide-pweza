## Move the boat

A boat moves across the top of the reef while Pweza looks for a home.

## Step 1

Click on the **boat sprite**.

![boat sprite](images/boat-sprite.png){:width="100px"}

## Step 2

Hide the boat when the **Green Flag** is clicked.

```blocks3
+when green flag clicked
+hide
```

## Step 3

Show the boat at the top right of the stage when it receives `search for home`{:class="block3events"}.

```blocks3
+when I receive [search for home v]
+go to x: (260) y: (170)
+show
```

## Step 4

Make the boat glide to the left, then back to the right, forever.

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

![The boat glides across the top of the reef.](images/step_10.gif){:width="450px"}
