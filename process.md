## Progress

### Learning how to make Components and link them

During the process of learning the svelte framework, I found out that making components and linking them is a piece of cake


In app.svelte:

```js
import Header from './components/header/header.svelte'
import Footer from './components/footer/footer.svelte'

<body>
  <Header />
  <Footer />
</body>

```

Footer.svelte:

```js
<footer>
  <div>
    <p>Rowin Danilo Ruizendaal</p>
    <a href="https://github.com/RowinRuizendaal/frontend-applications" target="_blank">
      <p>Bekijk mijn Repo op Github</p>
    </a>
  </div>
</footer>
```

I found out that you can style each svelte file and it is just the CSS inside the file, this way you don't have to worry about the correct operators of using the CSS (target selectors)


### Thinking about the style that I want my application in

During the last assessment, I've got good grades for my coding skills but there was a lack of my data storytelling concept, hearing I decided to give it a twist and I tried to make it more interesting.

I've asked multiple teachers about their thoughts this is what they've said:

Robert:

It is hard to make a kind of storytelling with the Dutch map, and Robert gave me the advice to make the tool cleaner and more professional so it would be better to look at without any kind of storytelling

Laurens:

I talked with Laurens about my concept and he gave me the advice to watch a video from Arjen Lubach where he explained that older people are having difficulties with the technology from the current year. So based on that I've decided to take that concept and make it more likable as a storytelling


### Watching the video

So I've decided to watch the video and made some conclusions about the video wich are:

- Older people prefer to pay with cash
- 10% of the older people know how internet banking
- More and more ATM's are disappearing
- The method of paying by cash will be gone in the future



### Making the visualization

So based on the conclusions that I've made on the video that I've watched I've tried to think about what kind of graph would fit the best to make sense with my story,
I've decided to stick with the Dutch map and gather more dots (plot data) to place on the map.

Finding the resources that I needed was a bit hard since Svelte is a kind of a 'new' framework, So I couldn't find any good tutorials that were explained in depth
so I've tried to stick with the ones that I could find, based on that I've made a visualization.


The first part of the framework wasn't that hard to learn because the tutorial page from Svelte was really good, and had some exercises with the. And I had some knowledge about the framework: Vue. So I was able to link the knowledge with learning this new framework.


So learning the HTML & CSS parts wasn't that hard at all, I also did not have any problems writing the javascript part until... I had to update my visualisation. So the idea was that if you pressed a button new data would be generated and it would reassign the dots on the map, however, this sounds easy it was a bit of a mindblown, while working on it I couldn't find the resource that I needed and I was a bit hectic.


Making global variables

```js
:root {
  --wit: #ffffff;
  --zwart: #000000;
  --blauw: #12355d;
  --roze: #e94560;
}
```

wich can be used in any component




So I've asked Gijs about what I can use to update the map with the new data that I was receiving from the button presses, he gave me the solutions to have a look at the:
[createEventDispatcher](https://svelte.dev/tutorial/component-events) which allows me to run events in other components.


filter.svelte

```js
  import { createEventDispatcher } from 'svelte'

    const dispatch = createEventDispatcher()

      const updatemap = (method) => {
    const paymentmethods = data.filter((row) => row.paymentmethod == method)
    newMapData(paymentmethods)
  }
  const newMapData = (data)  =>{
    dispatch('updateMap', {
      array: data,
    })

```

map.svelte

```js
  
  const updateMap = (event)  =>{
    plotData = event.detail.array // This returns the data that is being made from filter.svelte
  }

    <Dots dots={plotData} /> //Reassing the plot data to the dots components

  <Filter data={data} on:updateMap={updateMap} /> 

```

dots.svelte

```js
  export let dots

  {#each dots as plot}
  <circle
    class="circle"
    cx={projection([plot.location.longitude, plot.location.latitude])[0]}
    cy={projection([plot.location.longitude, plot.location.latitude])[1]}
    r="4px"
    on:mouseover={handleMouseOver(plot.areadesc)}
    on:mouseout={handleMouseOut}
    on:mousemove={mouseMove}
  />
{/each}

```

So with this updated pattern, I was able to make dots appear and disappear based on the buttons that the user clicked, This part took me longer then I expected because I haven't worked with this ever, even not in Vue, and learning it like this took a long time to understand what was going on.




