## Back to the start

Send Pweza back to the start after being spotted.

You're still working on the **pweza sprite**.

![pweza sprite](images/pweza-sprite.png){:width="100px"}

Start the search again.

```blocks3
if <<touching (boat v)?> and <(camouflage) < (70)>> then
start sound (Disconnect v)
switch costume to (surprise v)
say [Oh no, spotted!] for (3) seconds
+broadcast (search for home v)
end
```

## Now run your code

Click the **Green Flag** and move Pweza under the boat's light to check that Pweza goes back to the start.

![Pweza goes back to the start after being spotted.](images/step_14.gif){:width="450px"}
