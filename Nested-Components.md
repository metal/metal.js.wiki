Since we want to be able to separate business logic from rendering, it'd be really useful to be able to reference components on the template files. That would make it easier to correctly place the child component at the right position inside the parent, and would make the template more complete so it would be able to render the whole component by itself (see [Decorate](#decorate)).

This can already be done with SoyComponent. For example, let's say we have the Modal and Button components, and the modal wants to render buttons on its footer. Inside **modal.soy** we'd see the following:

```
{template .footer}
	{call Templates.Button.content}
		{param id: 'ok' /}
		{param label: 'Ok' /}
	{/call}
	{call Templates.Button.content}
		{param id: 'cancel' /}
		{param label: 'Cancel' /}
	{/call}
{/template}
```

When Modal is rendered, the two specified buttons will be rendered as well. Also, the button instances can be accessed from the `components` property inside the modal instance, indexed by their ids:

```js
modal.components.ok // The instance for the 'Ok' button
modal.components.cancel // The instance for the 'Cancel' button
```