### benefits of using the svelte framework

- Less code is being needed for it actually works
- Truly reactive

### Less code example

svelte:

```js
<script>
  let a = 1;
  let b = 2;
</script>

<input type="number" bind:value={a} />
<input type="number" bind:value={b} />

<p>{a} + {b} = {a + b}</p>
```

React:

```js
import React, { useState } from "react";
export default () => {
  const [a, setA] = useState(1);
  const [b, setB] = useState(2);
  function handleChangeA(event) {
    setA(+event.target.value);
  }
  function handleChangeB(event) {
    setB(+event.target.value);
  }
  return (
    <div>
      <input type="number" value={a} onChange={handleChangeA} />
      <input type="number" value={b} onChange={handleChangeB} />
      <p>
        {a} + {b} = {a + b}
      </p>
    </div>
  );
};
```

As we can see Svelte is doing much better than react in using the code


### Reactivity

In Svelte there is no API for reactiveness, it is implemented on the language level. Reactivity is important for the application, to keep DOM and state consistent. To make a variable reactive we need just to put $: in a front of it. Let’s take a look at an example:

```js
<script>
  let numbers = [1, 2, 3, 4];
  function addNumber() {
    numbers.push(numbers.length + 1);
  }
  $: sum = numbers.reduce((t, n) => t + n, 0);
</script>

<p>{numbers.join(' + ')} = {sum}</p>
<button on:click={addNumber}>Add a number</button>
```

### Svelte vs other frameworks in sizes

React + ReactDOM : 42.3KB min + gzip

Vue: 22KB min + gzip

Svelte: 2.9KB min + gzip