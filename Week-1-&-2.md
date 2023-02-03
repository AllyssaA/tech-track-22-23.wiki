# Research 

> _We're expecting you to conduct some research into public datasets today, and maybe explore possible ways of visualization. In addition, you're going to inspect some online and interactive visualizations and analyze them in order to decide possible methods of visualizing for your own project._

This week I've done some research on datasets and API's. I've looked into the Rijksmuseum API, a Harry Potter dataset and the Spotify API. Last year I used the Harry Potter API, I tried to create a data visualisation with D3. 

[Rijksmuseum API](https://data.rijksmuseum.nl/object-metadata/api/)

[Harry Potter Dataset](https://www.kaggle.com/datasets/gulsahdemiryurek/harry-potter-dataset)

[Spotify API](https://developer.spotify.com/documentation/web-api/)

# Ideas
This year I decided to use the Rijksmuseum API for my data visualisation. With this API you can look up aa lot of different artworks from a lot of artists. I came up with two different ideas.

**Idea 1:** Visualise a map of The Netherlands, when you click on a locations, you'll get to see all the artworks of that exact place. Plot artworks on the map of The Netherlands.

**Idea 2:** Search on materials for example material x has been used x times on artworks and then you'll see all the artworks on searched material.

# Concept
Looking further into the data of the API, I found out that the locations are written in text and not coordinates, which would make it harder to plot those places on a map with D3. 

After speaking to one of the lecturers idea 2 would also be a lot of work for the amount of time that I had for this project. So I altered idea number 2 into creating a bar chart on used materials and techniques by Rembrandt van Rijn. With the bar chart you'll be able to switch between used materials and techniques.

# Gastcollege Cas Obdamn, Dept Agency

Dept works with audiences and journeys/personas, uses of ab tests

Large design teams that set up brandin, context and creativity

heavier on tech more dependant on creative, system in between

**tech architecture**

customer data > business intellligence > machine learning > data activation

Team roles responsibilities

Topics use cases roadmap activation

use case sell/resell

Sales team goes to work > Data discovery  —- Project setup & roadmap > Svengers assemble(team samenstellen) —- Project start > Iterative sprints

Tech stack

SQL & Python

bash terraform JS, is not used often by Dept

JS for data activation on websites

Extract Load Transform (ELT)

Integratoin tooling

- Fivetran
- Adverity

Custom code

- Google cloud functies
- beam (framework geschreven in Java)
- Apache Airflow (Python)
- Docker

Data warehouse / Data lake

In practice

- you use on or the other
- you have combined setup
- Snowflake
- AWS Redshift
- BigQuery
- Azure Synapse Analytics

**Activation / Application**

Power BI

Business API’s intern

Machine Learning

- Supervised > train algorithms that to a data?? ging te snel
- Unsupervised > laat de machine zelf uitzoeken naar patronen
- Reinforcement > ???

1 Marketing KPI’s

2 operational KPIs,> verkopen wachttijden hoe gaat het in de distributie centrum

3 Measurement KPI’s

The Project:

- Working for online intelligence within Randstad Groep’s marketing department
- Finished and/or maintaining 6 use cases, BI or ML related
- Working with a team of 9 depsters 5 Randstad marketing analysts

Randstad tech stack

- cloud google cloud platform
- integration tool: apache airflow, cloud functions
- Datawarehouse bigquery
- Business Intelligence software: google data studio tableau
- Datamodeling
- Machine Learning
- Project management

Conversion intent in a nutshell:

- uses google analytics data to train algorithm
- supervised algorithm trains on web sessions w/ conversions
- algorithm puts users in three buckets low, middle, high
- buckets get pushed to GMP (and Facebook ads)
- marketeers can use the bucket to re-target

# Conclusion
I made the decision to use the Rijksmuseum API for this project. So far I've been able to fetch and log the data that I want to use.

```js
d3.json(
  'https://www.rijksmuseum.nl/api/nl/collection?key=0tlmzj3f&involvedMaker=Rembrandt+van+Rijn&ps=5'
)
  .then((data) => {
    // console.log(data?.facets[4].facets)
    return data?.facets[4].facets;
  })
  .then((data) => {
    // console.log(data)
    const result = data.filter((element) => element.key != 'papier');
    return result;
  })
```




