## Show Pweza again

Show Pweza again after Pweza leaves the rock.

You're still working on the **pweza sprite**.

![pweza sprite](images/pweza-sprite.png){:width="100px"}

Fade Pweza back in when Pweza is off the rock, until the camouflage is back to `0`{:class="block3operators"}.

```blocks3
if <touching color [#8e6aa6]?> then
if <(camouflage) < (70)> then
change [camouflage v] by (2)
end
else
+if <(camouflage) > (0)> then
change [camouflage v] by (-10)
+end
end
set [ghost v] effect to (camouflage)
```

## Now run your code

Click the **Green Flag** and stay on a rock until Pweza fades, then move off the rock to check that Pweza fades back in.

![Pweza fades on a rock, then fades back in off the rock.](images/step_10.gif){:width="450px"}
