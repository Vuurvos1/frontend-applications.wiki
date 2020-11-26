# Local Storage

Instead of having to fetch all data for the visualizations every time you load the page I choose to save all data into local storage, this can be done using `localStorage.getItem()` and `localStorage.setItem()`. Inside the brackets of these functions, you can pass a key to store and find your data.

```js
const rocket = {
  symbol: '🚀',
  name: 'Satrun V',
};

// save data to local Storage
// stringify the object since you can only store strings
localStorage.setItem('rocket', JSON.stringify(rocket));

// get data from the local storage
// convert the string from local storage back to an object
console.log(JSON.parse(localStorage.getItem('rocket')));
// -> { symbol: '🚀', name: 'Satrun V' }
```

So I created a function that checks if all the data already exists in local storage and if so it uses the data from local storage, otherwise, it fetches the data formatted data from Gist.

One thing to note about Local Storage is that you can only save 5MB of data so for large datasets this could not be used.

## Implementation inside my app

```js
// check if there is saved data
if (localStorage.getItem('geoData') && localStorage.getItem('points')) {
  geoData = JSON.parse(localStorage.getItem('geoData'));
  points = JSON.parse(localStorage.getItem('points'));
} else {
  // fetch and save data if not found
  const geoDataUrl =
    'https://cartomap.github.io/nl/wgs84/arbeidsmarktregio_2020.geojson';
  const pointsUrl = `https://gist.githubusercontent.com/Vuurvos1/0f2e26a2e24732991f0d5b0120d8bb99/raw/a1f2c961e1c0c6bb4f17185b7c11dca240d51e2a/geoSpecCombined.json`;

  [geoData, points] = await Promise.all([
    await (await fetch(geoDataUrl)).json(),
    await (await fetch(pointsUrl)).json(),
  ]);

  // save data to local storage
  localStorage.setItem('geoData', JSON.stringify(geoData));
  localStorage.setItem('points', JSON.stringify(points));
}
```
