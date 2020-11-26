# 🔗 Svelte

## Content

- [💡 The Basics](#-The-Basics)
- [🧱 Componets](#-Components)
- [🗃 State](#-State)
- [🦠 Lifecycle](#-Components)
- [📝 Sources](#-Sources)

## 💡 The Basics

I started my Svelte adventure by watching some videos about how to build a simple list app using Svelte and completing [the tutorial](https://svelte.dev/tutorial/basics) on their site. Once I finished these and had somewhat of an idea how Svelte worked, I downloaded the boilerplate from Svelte. This template is quite a bare-bones and contains no real file structure but contains everything to need to build you first Svelte app.

## 🧱 Components

The basic layout of a Svelte component is very HTML like, I use the script, style and HTML order for all of my components but you can order them however you want.

```html
<script>
  // logic goes here
</script>

<style>
  /* style goes here */
</style>

<!-- HTML goes here -->
```

### Templating

Svelte has a few very handy features for making elements
Importing other components looks a lot how you would do it using Node.js for example.

_app.svelte_

```html
<script>
  import Component from './component.svelte';
</script>

<Component />
```

_component.sveltge_

```html
<h1>Hello World!</h1>
```

Once you run this code it will create a page containing an h1 containing `Hello World!`

### Passing data

Passing data between can be done in a couple of ways. You can pass data straight into a component or use stores (see also [stores](#stores)).

_app.svelte_

```html
<script>
  import Component from './components/component.svelte';

  const emojiData = ['🎉', '😂', '🦝', '🤔'];
</script>

<!-- HTML goes here -->
<Component {emojiData} />
```

Inside our component, we have to make sure to export the variable we want to receive form the other file

_components/component.svelte_

```html
<script>
  export let emojiData;
</script>

<!-- Inside our component we can now loop over the data we passed into it -->
<ul>
  {#each emojiData as emoji}
  <li>{emoji}</li>
  {/each}
</ul>
```

### In my project

In my project, I used components for every graph so they could be easily reused, you only need to feed them different data.

_app.svelte_

```html
<script>
  // The implementation in my app is a bit more complex than this
  let data = fetch(dataUrls);
</script>

<main>
  <HexMap {data} />
</main>
```

_hexmap.svelte_

```html
<script>
  export let data;

  // do my data transformations
</script>

<!-- build the SVG using Svelte -->
<svg class="hexMap">
  <g>
    {#each data as hex}
      <path
        d={hex.hexagon()}
        transform={`translate(${hex.x} ${hex.y})`}
        fill={!hex.pointDensity ? '#fff' : colourScale(hexagon.pointDensity)}
        class={data.length > 0 ? 'point' : ''}
        stroke="#F4EB9F">
      </path>
    {/each}
  </g>
</svg>
```

<!-- done -->

## 🗃 State

### Context

Svelte has a context API that is great for cross-component communication. You can make a variable available anywhere in your app by setting it in the context and associating it with a key

```html
<script>
  // import the build in setContext function from svelte
  import { setContext } from 'svelte';

  const shrimpObj = {
    profile: '🦐',
    age: 2,
  };

  setContext('shrimp', shrimpObj);
</script>
```

by doing this we can now access our shrimp object anywhere in our app with the `shrimp` keyword

```html
<script>
  import { getContext } from 'svelte';

  const shrimpObj = getContext('shrimp');
</script>
```

However, get and setContext can only be used in the same component or a component in the same component tree. But Svelte has a neat trick up its sleeve to share values across component trees: _stores_

### Stores

In the most basic way, a store is an object that holds a value and allows you to be notified when this value changes.
Svelte has two kinds of stores for handling state in applications: `writable` and `readable`

#### Writable stores

Writable stores are objects that hold values that can be accessed by different components inside an app. When using a writable store you can create a variable and then pass it around and alter anywhere in your app

when a writable store is created it comes with a `set` and `update` method

##### Set

Sets a store value if the store value is not equal to it.

##### Update

Update takes a callback and takes one of the existing values in the store and returns the new value

#### Readable stores

Readable stores are a lot like writable stores. Readables stores hold an object but they can not be updated from external components. When using a readable store, you have to set its value when you create it. Readable stores are mostly used to for data that you need to be immutable.

<!-- done -->

## 🦠 Lifecycle

Every component in Svelte has a lifecycle that starts when it is created and ends when it is destroyed. There are a few functions that allow you to run code at given moments during this lifecycle.

### On Mount

`onMount` runs after the component is first rendered to the DOM

### On Destroy

`onDestory` runs whenever an element is destroyed as the name implies.

this can be used to clean up components that aren't relevant anymore to prevent memory leaks

### Before and After Update

The `beforeUpdate` function schedules work to happen before the DOM has been updated. The `afterUpdate` function runs right once the DOM is in sync with your data.

### Tick

Tick works a bit different than all other lifecycle functions, Ticks returns a promise that resolves as soon as the pending changes have been applied to the DOM (or immediately when there are no pending state changes)

When a component state is updated in Svelte, it doesn't update the DOM immediately. It waits until the next microtask to see if there are any other changed that need to be applied. Doing it this way (using microtasks) saves on and unnecessary updates and it give the browser the chance to batch things more effectively.

## 📝 Sources

- https://svelte.dev/tutorial/
- https://blog.logrocket.com/application-state-management-with-svelte/
- https://flaviocopes.com/svelte-lifecycle-events/
- https://developer.mozilla.org/en-US/docs/Learn/Tools_and_testing/Client-side_JavaScript_frameworks/Svelte_reactivity_lifecycle_accessibility
