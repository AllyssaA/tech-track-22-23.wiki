# Reflection

The last 3 weeks of this course I was only able to attend once a week because of my internship. Which is why I'm doing this resit. Before going into the first assessment I knew that my work wasn't enough to pass this course. I got a couple of pointers on my work and this time I improved on my work.

One of the points Vincent made was on how to add a tooltip. I was struggling early on with that. He explained how I could get it to work and showed me one of his coding examples. Another point he made was to add a filter to my visualisation and a short intro text. I applied his feedback on to the latest version of my project.

If I had more time on this project I would've made a comparison between different artists, between the materials and techniques that artist A has used compared to artist B.

## What could have gone better?
One thing that I could improve on is refactoring my code and making this project more modular so I'm not repeating pieces of code. Right now I basically got 2 blocks of code that are the same. The first part is the main function where the bar chart fills up with the first fetch of data. This is so that the chart is filled once the page is loaded.
```js
// Main function to load in the first artist
async function main() {
  onChange();
  const d = await fetchData(api_url);
  console.log(d);
  let xy = d.facets[4].facets;
  const result = xy.filter((element) => element.key != "papier");
  drawChart(result); // Draw the chart.
}
```
The second part is when you select a different artist from the dropdown list. Which is basically the same code as in the main function. I did not have enough time to figure out a solution for this.
```js
// Redraw chart when artist get selected
d3.select("#artists").on("change", async () => {
  onChange();
  const d = await fetchData(api_url);
  console.log(d);
  let xy = d.facets[4].facets;
  const result = xy.filter((element) => element.key != "papier");
  drawChart(result); // Draw the chart.
});
```
Another thing I like to mention is the overall styling. I spent a lot of time on making the chart work and make sure to make use of the enter(), update() and exit() methods. I spent less time on styling and a lot of time on getting data in the chart.

## What am I proud of?
Being able to update and remove data from the chart and showing different types of data per artist.
