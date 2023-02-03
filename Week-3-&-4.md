# Lecture notes
Data Driven Documents (D3.js)

[D3.js - Data-Driven Documents](https://d3js.org/)

Manipulating documents based on data.

D3.js gives you a lot of options to visualize data, more freedom with D3 to visualize, make use of storytelling by using D3, you can control everything in D3, no restrictions when you’re using D3.

Selections: in d3 select all rect  and replace with data, which element would I like to change

Joins: I have a dataset in 1 rect but I want to multiply

Scale: Visualize on the right height and width

Ticks: waar de ticks moeten komen, hoe vaak moet er een tick in beeld komen

**Scales in D3**

Domain between 30 and 100

Range between 0 and 100

Continuous scale, every number is allowed

Continuous → Discrete, elk getal opdelen in hokjes

Discrete → Discrete verdelen in hokjes, afgebakende woorden

# Guest lecture  Wimer - Clarify

maken animaties, workshops, websites,, workshops etc alles staat in het teken van verhelderen aka clarify.

Clarify maakt informatie duidelijker - Information Design

PBL - nature based solutions

Planbureau voor de leefomgeving - orgaan van Rijksoverheid

Scenarios voor herstel klimaatschade

Data uit toekomstmodellen Globaal en regionaal

Doelgroep: voor beleidsmedewerkers en leken - versimpelen

1. Informatieanalyse, raporten en tabellen, verdiepen in de wereld, gesprekken met de klant, lezen, research
2. Structuurschema - structuur toepassen aan alle informatie
3. Conceptschetsen - je weet wat je wilt vertellen en daar kan je een concept meemaken, overleggen met de klant
4. Visueel ontwerp - kleuren bepalen, typografie bepalen, hoe het visueel erkomt uit te zien, ontwerpen in Figma
5. Development - je hebt het design, je weet wat er moet komen aka aan het werk en hoofdpijn 

Intake - rapporten lezen, schetsen, grafieken, tabellen, afbeeldingen

Informatie Analyse - samen met de klant informatie analysern, wat is de inhoud van het verhaal?, gebruik van mindmaps, live tekenaars doen soms mee om de data beter te kunnen begrijpen, schetsen

Structuur - Angle, Framing, Focus, je moet samen met de klant een invalshoek (angle) bepalen wat je wilt vertellen

Conceptschetsen maken - concept schetsen presenteren

# Conclusion
The past 2 weeks I worked on placing the fetched data into a bar chart. 

First I defined the sizing of the chart.
```js
const margin = { top: 30, right: 30, bottom: 70, left: 60 },
  width =
    document.querySelector('#graph').clientWidth - margin.left - margin.right,
  height =
    document.querySelector('#graph').clientWidth - margin.top - margin.bottom;

const svg = d3
  .select('#graph')
  .append('svg')
  .attr('width', width + margin.left + margin.right)
  .attr('height', height + margin.top + margin.bottom)
  .append('g')
  .attr('transform', `translate(${margin.left}, ${margin.top})`);
``` 

Then I needed to actually do something with the data that I've fetched the previous weeks, placing data on the x and y axis. The d.key value holds the material name and the d.value holds the amount of materials

```js
.then((data) => {
    console.log(data);
    const x = d3
      .scaleBand()
      .range([0, width])
      .domain(data.map((d) => d.key))
      .padding(0.5);
    svg
      .append('g')
      .attr('transform', `translate(0, ${height})`)
      .call(d3.axisBottom(x))
      .selectAll('text')
      .attr('transform', 'translate(-10,0)rotate(-45)')
      .style('text-anchor', 'end')
      .style('font-size', '16px');

    const y = d3
      .scaleLinear()
      // Give Yaxis a minimum and max value with extent
      .domain(d3.extent(data.map((d) => d.value)))
      // Give de Yaxis an array with 2 elements low value to largest value
      .domain([0, d3.max(data.map((d) => d.value))])
      .range([height, 0]);
    svg.append('g').call(d3.axisLeft(y));

    svg
      .selectAll('bar')
      .data(data)
      .enter()
      .append('rect')
      .attr('x', (d) => x(d.key))
      .attr('y', (d) => y(d.value))
      .attr('width', x.bandwidth())
      .attr('height', (d) => height - y(d.value))
      .attr('fill', "#ffcc00");
  });

```

