Another feature Metal.js has that can be very useful is the ability to declare events inside templates, directly on the desired element. Besides being simple and intuitive, this feature allows Metal.js to handle attaching events itself, and so this can be done in the best way possible, with [delegates](https://learn.jquery.com/events/event-delegation/) for example, without the user having worry about that at all.

By using SoyComponent, for example, you can add inline listeners like this:

```
{template .button}
	<button id="{$id}-button" data-onclick="handleClick"></button>
{/template}
```

Then, you just need to define a `handleClick` method on your component, and it will be called whenever the event is triggered.

It's also possible to add multiple functions to listen to the same event on the same element, by just separating them by commas. For example:

```
{template .button}
	<button id="{$id}-button" data-onclick="handleClick,anotherHandleClick"></button>
{/template}
```
Now both the `handleClick` and the `anotherHandleClick` methods will be called on your component for each click on that button.