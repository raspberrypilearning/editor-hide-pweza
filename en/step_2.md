## Go to the reef

The search for a new home starts on the reef.

You're still working on the **pweza sprite**.

![pweza sprite](images/pweza-sprite.png){:width="100px"}

## Step 1

Switch to the **reef** backdrop when Pweza finishes talking.

```blocks3
when green flag clicked
go to x: (-189) y: (-116)
switch costume to (sad v)
say [My home is full of rubbish!] for (2) seconds
say [Help me find a new home.] for (2) seconds
+switch backdrop to (reef v)
```

## Step 2

Add a `broadcast`{:class="block3events"} block with a new message called `search for home`{:class="block3events"}.

```blocks3
when green flag clicked
go to x: (-189) y: (-116)
switch costume to (sad v)
say [My home is full of rubbish!] for (2) seconds
say [Help me find a new home.] for (2) seconds
switch backdrop to (reef v)
+broadcast (search for home v)
```

> [!TIP]
>
> Click the drop-down and choose **New message**.
>
> ![The broadcast drop-down with New message.](images/new-message.png){:width="450px"}

## Step 3

Make Pweza say one more thing.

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

Click the **Green Flag** and check that the backdrop changes to the **reef** and Pweza says Hide from the boat!

![The backdrop changes to the reef and Pweza says Hide from the boat!](images/step_2.gif){:width="450px"}
