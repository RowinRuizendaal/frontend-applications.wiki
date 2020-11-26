### Localstorage

So after Laurens showed us how local storage worked, I've decided to implement this in my own application.

```js
  const fetchData = async () => {
    if (localStorage.getItem('plotData')) {
      plotData = JSON.parse(localStorage.getItem('plotData'))
      return plotData
    } else {
      const dataset = await fetch('https://gist.githubusercontent.com/RowinRuizendaal/4db72bcb197b05ac444d281da70110ae/raw/ccf99e232fcfe63fc2f2953459744b7dce608589/betaalmethode_new.json')
      const json = await dataset.json()
      plotData = json
      localStorage.setItem('plotData', JSON.stringify(plotData))
      return plotData
    }
  }
```

This function checks if there is any local storage named plotData if so, the plotdata will be filled up from the local storage item, if the item does not exist we will fetch data and store it into an item named: 'plotData'

![localstorage](https://raw.githubusercontent.com/wiki/RowinRuizendaal/functional-programming/assets/localstorage.png)

Results in the browser for the local storage ^