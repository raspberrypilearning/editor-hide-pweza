## Stay a little visible

Stop the fading before Pweza disappears.

You're still working on the **pweza sprite**.

![pweza sprite](images/pweza-sprite.png){:width="100px"}

## Step 1

Add an `and`{:class="block3operators"} block to the rock `if then`{:class="block3control"} block.

Put the `touching color`{:class="block3sensing"} block in the left side.

```blocks3
if <<touching color [#8e6aa6]?> and <>> then
change [camouflage v] by (2)
end
```

## Step 2

Add a `less than`{:class="block3operators"} block to the right side, to check that `camouflage`{:class="block3variables"} is less than `70`.

```blocks3
if <<touching color [#8e6aa6]?> and <(camouflage) < (70)>> then
change [camouflage v] by (2)
end
```

## Now run your code

Click the **Green Flag** and stay on a rock to check that Pweza fades but does not disappear.

![Pweza fades on a rock but does not disappear.](images/step_18.gif){:width="450px"}
