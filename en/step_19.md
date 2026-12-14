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

## Step 3

Make Pweza tell the player to hide from the boat, after the search starts.

```blocks3
when green flag clicked
go to x: (-189) y: (-116)
switch costume to (sad v)
say [My home is full of rubbish!] for (2) seconds
say [Help me find a new home.] for (2) seconds
switch backdrop to (reef v)
broadcast (search for home v)
+say [Hide from the boat!] for (2) seconds
```

## Now run your code

Click the **Green Flag** and check that Pweza says Hide from the boat!, then stay on a rock until Pweza fades to check that the boat's light passes over without spotting Pweza.

![The boat's light passes over Pweza on a rock.](images/step_19.gif){:width="450px"}
