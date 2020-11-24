## Svelte components

### What is an component?

'Component frameworks are sets of well-defined interfaces that establish the protocols for component cooperation within the framework. These protocols are used by component developers to ensure the interoperability of their components within the scope of a given framework.'

### Having a closer look into components

App.svelte

```js
<script>
	import RedThing from './RedThing.svelte';
	import GreenThing from './GreenThing.svelte';
	import BlueThing from './BlueThing.svelte';

	const options = [
		{ color: 'red',   component: RedThing   },
		{ color: 'green', component: GreenThing },
		{ color: 'blue',  component: BlueThing  },
	];

	let selected = options[0];
</script>

<select bind:value={selected}>
	{#each options as option}
		<option value={option}>{option.color}</option>
	{/each}
</select>

{#if selected.color === 'red'}
	<RedThing/>
{:else if selected.color === 'green'}
	<GreenThing/>
{:else if selected.color === 'blue'}
	<BlueThing/>
{/if}
```

We import the componenets that we want to use inside the app and we have a dropdown with a foreach and an if, decided on the color that we pick, an componenet will handle the rest for us, have a look at the components:

BlueThing.svelte

```js
<style>
	strong { color: blue; }
</style>

<strong>blue thing</strong>
```

GreenThing.svelte

```js
<style>
	strong { color: green; }
</style>

<strong>green thing</strong>
```

RedThing.svelte

```js
<style>
	strong { color: red; }
</style>

<strong>red thing</strong>
```

### Using componenets in my own code

App.svelte

```js
import Info from "./components/infobar/info.svelte";
import Map from "./components/d3-map/map.svelte";
import Footer from "./components/footer/footer.svelte";

<body>
  <main>
    <div class="header">
      <h1>Waar kan je nog vandaag de dag nog contant betalen?</h1>
    </div>
    <section class="waar-kun-je-hoe-betalen">
      <h2>Waar kun je hoe betalen?</h2>
      <p>
        Onderstaande Kaart laat zien waar je nog kan betalen met een specifieke
        betaalmethode, u kunt op de kaart inzoomen door hier op te klikken.
      </p>
      <Info message={"Dit is een bericht met props in Svelte #dummytekst"} />
      <Map />
    </section>
    <section class="vergelijk-prijzen">
      <p>
        Onderstaande Kaart laat zien waar je nog kan betalen met een specifieke
        betaalmethode, u kunt op de kaart inzoomen door hier op te klikken.
      </p>
      <Info message={"Dit is een nieuwe melding, TODO adding better text"} />
    </section>
  </main>
  <Footer />
</body>;
```

Info.svelte

```js
export let message;

<p class="info">{message}</p>;
```

Map.svelte

```js
  import { geoMercator, geoPath } from 'd3'
  import { onMount } from 'svelte'
  import { feature } from 'topojson'
  import Dots from '../d3-map/dots/map-dots.svelte'
  import Filter from '../d3-map/filter/filter.svelte'

  import {
    handleMouseOver,
    handleMouseOut,
    mouseMove,
  } from '../scripts/mouse-actions'

  function hanldeMessage(event) {
    console.log(event.detail.text)
    return event.detail.text
  }

  let data = []
  const projection = geoMercator().scale(6000).center([5.116667, 52.17])

  let currentProj = projection
  let path = geoPath().projection(currentProj)

  onMount(async function () {
    const response = await fetch(
      'https://cartomap.github.io/nl/wgs84/gemeente_2020.topojson'
    )
    const json = await response.json()
    const topoData = feature(json, json.objects.gemeente_2020)
    const land = {
      ...topoData,
      features: topoData.features,
    }

    data = land.features
  })


<svg width="960" height="500">
  {#each data as feature}
    <path
      d={path(feature)}
      on:mouseover={handleMouseOver(feature.properties.statnaam)}
      on:mouseout={handleMouseOut}
      on:mousemove={mouseMove}
    />
  {/each}
  <Dots />
</svg>

<Filter on:updateMap={hanldeMessage} />

```

And much more ༼ つ ◕_◕ ༽つ

### Sources

https://www.igi-global.com/dictionary/component-framework/4912
