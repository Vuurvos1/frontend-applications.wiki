# Svelte and D3

When creating my visualizations inside of Svelte I choose to use D3 for all of my data calculations but instead of building my SVG's using D3 I choose to build them using Svelte. I could still use D3 to also build my visualizations, but choose not to since bot Svelte and D3 want to control the DOM and this might lead to conflicts.

**From D3 code**

```js
mapSvg
  .append('g')
  .selectAll('path')
  .data(hex.grid.layout)
  .enter()
  .append('path')
  .attr('d', hex.hexagon())
  .attr('transform', (d) => `translate(${d.x} ${d.y})`)
  .style('fill', (d) =>
    !d.pointDensity ? '#fff' : colourScale(d.pointDensity)
  )
  .attr('class', (d) => {
    if (d.length > 0) {
      return 'point';
    }
  })
  .style('stroke', '#F4EB9F')
  .on('click', (e, d) => {
    d.datapoints > 0 ? drawBarChart(d) : null;
  })
  .append('title')
  .text((d) => {
    let totalCapacity = 0;
    for (let i = 0; i < d.length; i++) {
      totalCapacity += Number(d[i].capacity);
    }
    return `Total capacity: ${totalCapacity}`;
  });
```

**To Svelte code**

```html
<script>
  function calculateCapacity(array) {
    let totalCapacity = 0;
    for (let i = 0; i < array.length; i++) {
      totalCapacity += Number(array[i].capacity);
    }
    return `Total capacity: ${totalCapacity}`;
  }
</script>

<svg class="hexMap" viewBox={`0 0 ${width} ${height}`}>
  <g>
    {#each hex.grid.layout as hexagon}
      <path
        d={hex.hexagon()}
        transform={`translate(${hexagon.x} ${hexagon.y})`}
        fill={!hexagon.pointDensity ? '#fff' : colourScale(hexagon.pointDensity)}
        class={hexagon.length > 0 ? 'point' : ''}
        stroke="#F4EB9F">
        <title>{calculateCapacity(hexagon)}</title>
      </path>
    {/each}
  </g>
</svg>
```

In my opinion, the Svelte version is a lot more readable and explicit, instead of a long D3 function chain where you have to add every element separately. Which can lead into very long chains which can be hard to read and understand.

Instead of using enter and append in D3, you can use each loop in Svelte to loop over the data array and then create elements based on this data.

Unlike the Svelte way where you can exactly see how your element is going to look and how it will be structured. It also is very HTML like which is easy to read
