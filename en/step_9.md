## Make Pweza visible on rocks

Stop the fading before Pweza disappears.

You're still working on the **pweza sprite**.

![pweza sprite](images/pweza-sprite.png){:width="100px"}

## Step 1

Add a new check inside the rock check.

```blocks3
if <touching color [#8e6aa6]?> then
+if <> then
change [camouflage v] by (2)
+end
else
end
```

## Step 2

Only fade while the camouflage is less than `70`{:class="block3operators"}.

```blocks3
if <touching color [#8e6aa6]?> then
if <(camouflage) < (70)> then
change [camouflage v] by (2)
end
else
end
```

## Step 3

Reset the camouflage when you start the game.

```blocks3
when green flag clicked
+set [camouflage v] to (0)
go to x: (-189) y: (-140)
switch costume to (sad v)
say [My home is full of rubbish!] for (2) seconds
say [Help me find a new home.] for (2) seconds
switch backdrop to (reef v)
broadcast (search for home v)
```

## Now run your code

Click the **Green Flag** and stay on a rock to check that Pweza fades but does not disappear.

![Pweza fades on a rock but does not disappear.](images/step_9.gif){:width="450px"}
