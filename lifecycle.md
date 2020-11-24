## Svelte lifecycle

### What is an lifecycle

'Every component has a lifecycle that starts when it is created, and ends when it is destroyed. There are a handful of functions that allow you to run code at key moments during that lifecycle.'

### Diffrent kind of Lifecycle

- OnMount
- OnDestroy
- BeforeUpdate & AfterUpdate
- Tick

### Onmount

The one you'll use most frequently is onMount, which runs after the component is first rendered to the DOM. We briefly encountered it when we needed to interact with a canvas element after it had been rendered.

```js
	import { onMount } from 'svelte';

	let photos = [];

	onMount(async () => {
		const res = await fetch(`https://jsonplaceholder.typicode.com/photos?_limit=20`);
		photos = await res.json();
	});


<h1>Photo album</h1>

<div class="photos">
	{#each photos as photo}
		<figure>
			<img src={photo.thumbnailUrl} alt={photo.title}>
			<figcaption>{photo.title}</figcaption>
		</figure>
	{:else}
		<!-- this block renders when photos.length === 0 -->
		<p>loading...</p>
	{/each}
</div>
```

### OnDestroy

To run code when your component is destroyed, use onDestroy. For example, we can add a setInterval function when our component initialises, and clean it up when it's no longer relevant. Doing so prevents memory leaks.

App.svelte

```js
import { onDestroy } from "svelte";

let seconds = 0;

<p>
  The page has been open for
  {seconds} {seconds === 1 ? "second" : "seconds"}
</p>;
```

Utils.js

```js
import { onDestroy } from "svelte";

export function onInterval(callback, milliseconds) {
  // implementation goes here
}
```

### beforeUpdate and afterUpdate

The beforeUpdate function schedules work to happen immediately before the DOM has been updated. afterUpdate is its counterpart, used for running code once the DOM is in sync with your data.

```js
let div;
let autoscroll;

beforeUpdate(() => {
  autoscroll = div && div.offsetHeight + div.scrollTop > div.scrollHeight - 20;
});

afterUpdate(() => {
  if (autoscroll) div.scrollTo(0, div.scrollHeight);
});
```

### Tick

The tick function is unlike other lifecycle functions in that you can call it any time, not just when the component first initialises. It returns a promise that resolves as soon as any pending state changes have been applied to the DOM (or immediately, if there are no pending state changes).

```js
import { tick } from "svelte";

let text = `Select some text and hit the tab key to toggle uppercase`;

async function handleKeydown(event) {
  if (event.key !== "Tab") return;

  event.preventDefault();

  const { selectionStart, selectionEnd, value } = this;
  const selection = value.slice(selectionStart, selectionEnd);

  const replacement = /[a-z]/.test(selection)
    ? selection.toUpperCase()
    : selection.toLowerCase();

  text =
    value.slice(0, selectionStart) + replacement + value.slice(selectionEnd);

  await tick();
  this.selectionStart = selectionStart;
  this.selectionEnd = selectionEnd;
}
<textarea value={text} on:keydown={handleKeydown}></textarea>;
```

### Sources

https://svelte.dev/tutorial/
