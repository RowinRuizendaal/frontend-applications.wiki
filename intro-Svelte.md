## First Svelte application(s)

### Learning svelte from the tutorial website

Before making an assignment with the framework I decided to complete the tutorial on the official svelte website that you can find here [svelte](https://svelte.dev/tutorial/basics)

what the tutorial covered:

- Introduction
- Reactivity
- Props
- Logic
- Events
- Bindings
- Lifecycle
- Stores
- Motion
- Transitions
- Animations
- Actions
- Classes
- Component composition
- Context API
- Special Elements
- Module context
- Debugging

#### Svelte application with API from Giphy

##### Introduction to using svelte as a single app

```js
<script>
let search = '';
let loading = false;
const API_URL = 'https://api.giphy.com/v1/gifs/search?api_key=YOUR_API_KEY&q='

let gifs = [];

const formSubmitted = async (event) => {
	event.preventDefault();
	loading = true;
	gifs = []
	const url = `${API_URL}${search}`
	const response = await fetch(url);
	const json = await response.json();
	gifs = json.data.map(gif => gif.images.fixed_height.url)
	loading = false;
}
</script>

<style>
	.results {
		column-count: 3;
	}

	img {
		width: 100%;
		height: auto;
	}
</style>

<form on:submit={formSubmitted}>
	<label for="search">Search</label>
	<input bind:value={search} id='search' name='search' />
	<button type="submit">GO</button>
</form>

{#if loading}
<img src="https://i.pinimg.com/originals/3f/2c/97/3f2c979b214d06e9caab8ba8326864f3.gif" alt="Loading">
{/if}

<div class="results">
	{#each gifs as gif}
		<img src={gif} alt="gif">
	{/each}
</div>

```

###### Learning progress

- [x] **Installation / setup** - Installing svelte for first time - Inspecting base files and setup

- [x] **Bind an input** - Bind a value of search into an input field

- [x] **DOM Events** - Manipulate the dom with new results (gif)

- [x] **Conditional Rendering** - Show loading screen if loading is true else, hide it

- [x] **Async Request** - Fetch data and wait for the data for being fetched

- [x] Iterate over data - New results are in a for each loop, which results in a page of result of gifs

- [x] Deploy with surge - Introduction with surge - Deploying my first website with surge

[Live demo](http://descriptive-mark.surge.sh/)

#### Sources

https://www.youtube.com/watch?v=13L02Co52Dc&ab_channel=CodingGarden
