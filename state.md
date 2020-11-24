## Svelte state management

### What is a state

'In early JavaScript frameworks like Angular JS, it was common to have all the state in your application embedded inside routes, services, controllers, local storage, and session storage. This practice soon became awkward due to the fact that as applications got larger, it got hard to keep track of what was being stored where. The improvement came in the form of state management libraries such as Redux and Vuex.

Newer frameworks like Svelte have taken a more simplistic approach to state management – eliminating the need to install libraries and instead of offering stores that manage state within the framework. In this blog post, we’ll go through how Svelte manages and handles state in an application.'

### Context in Svelte

```js
import { setContext } from "svelte";

const thisObject = {};

setContext("thisKey", thisObject);
```

To make thisKey available in a different component within the app, simply import it using the getContext function:

```js
import { getContext } from "svelte";

const thisObject = getContext("thisKey");
```

### Working with Svelte stores

As an app increases in size, it tends to increase in complexity. At this point, it’s not a great idea to nest certain parts of the app’s state in the app’s component hierarchy. You’ll have some properties that need to be accessed by different components. Svelte handles this type of property via stores – a store is an object that holds a value and allows you to be notified of when that value changes. Svelte has two kinds of stores for handling state in applications: writable and readable stores.

### Writeable stores

Writable stores are objects that hold values or properties that can be accessed by different components within an app. Let’s use the writable store to hold a value that we can then alter or pass around our app. To access this value, you would export it from the store and save it as a JavaScript file:

<!-- location.js -->

```js
import writable from "svelte/store";

export const city = writable("New York");
```

Then import it into any other component where it’s needed like this:

```js
import { city } from "./location.js";
```

The value in a writable store can be altered. Should you need to change the value of city in any component where it is imported, you can use the set() method:

```js
<!-- Map.svelte -->

  import { city } from './location.js'

  city.set('Washington')

```

### Readable stores

Like writable stores, readable stores hold objects but they cannot be updated from external components. When using a readable store, you have to set its value from when you create it. Readable stores are mostly used to handle data that you need to be immutable. Here’s an example of what you would handle using a readable store – a counter:

```js
<!-- counter.js -->
import { readable } from "svelte/store";

export const counter = readable(0, (set) => {
  setTimeout(() => {
    set(1);
  }, 1000);
});
```

The counter above can then be imported into another component like this:

```js
<!-- Home.svelte-->

  import { counter } from './store.js'

<h1>You have {$counter} seconds left!<h1>
```

### Sources

https://blog.logrocket.com/application-state-management-with-svelte/
