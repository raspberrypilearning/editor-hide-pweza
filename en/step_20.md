## Hide from the boat

The boat only spots Pweza when Pweza is not camouflaged.

You're still working on the **pweza sprite**.

![pweza sprite](images/pweza-sprite.png){:width="100px"}

## Step 1

Add an `and`{:class="block3operators"} block to the boat `if then`{:class="block3control"} block.

Put the `touching`{:class="block3sensing"} block in the left side.

```blocks3
if <<touching (boat v)?> and <>> then
start sound (Disconnect v)
switch costume to (surprise v)
say [Oh no, spotted!] for (3) seconds
broadcast (search for home v)
end
```

## Step 2

Add a `less than`{:class="block3operators"} block to the right side, to check that `camouflage`{:class="block3variables"} is less than `70`.

```blocks3
if <<touching (boat v)?> and <(camouflage) < (70)>> then
start sound (Disconnect v)
switch costume to (surprise v)
say [Oh no, spotted!] for (3) seconds
broadcast (search for home v)
end
```

## Now run your code

Click the **Green Flag** and stay on a rock until Pweza fades, then check that the boat's light passes over Pweza without spotting Pweza.

![The boat's light passes over Pweza on a rock.](images/step_20.gif){:width="450px"}
