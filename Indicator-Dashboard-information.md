## What is a Python Indicator Dashboard? 

It is a programmatic way to access and analyze the initiative data provided by your city and to build insightful infographics that convey a snapshot view of your city’s performance. 

## Why would I use it? 

Cities and towns are increasingly participating in the Open Data goal of making civic data free to reuse and republish. For tech-savvy citizens, our Python Indicator Dashboards provide a means to get started with using that data. For a given dataset configured to your city’s Hub Initiatives, we have prepared scripts that quickly generate meaningful statistics, charts and maps.  

And the benefit of having them scripted in a Python Notebook? You have the power to customize or rewrite the scripts to generate analyses per your specific needs. You may also be creative and bring in other open data to expand your findings. The analytics generated are reproducible, implying that you may share your work with other citizens in your community for them to quickly get to the progress you made and build off of your work. 

 

## Motivation 

To ease into the process of making data open and working with open data, we have put together a recommended list of key datasets or Indicators that, if provided and configured, can generate dashboards and meaningful analytics. 

Hub's Indicators for Governments can be conceptually classified into the following three categories: 

* **Measures** are data measured over space and time that indicate trends, outliers and comparisons. Eg. Crime, Street crashes, parking violations 

* **Places** are important locations that support common public service. Eg. Schools, Hospitals, Transit Stops 

* **Boundaries** are distinct areas that denote an administrative, operational, or conceptual limit. Eg. Neighborhoods, Census Tracts, Counties 

 
Categorizing data into these explanatory types helps generalize them to understand and analyze them appropriately.  

For instance, a temporal analysis applies to a **Measure**, whereas it is critical to observe how accessible a **Place** is to the areas around it. A **Boundary**, on the other hand, provides a great sub-division to aggregate your **Measures/Places** against and to notice their effect on demographics. Click [here](https://github.com/esridc/Indicator-Dashboard/blob/master/Python%20dashboards.ipynb) to see an example. 

 
## Getting started with it 

For cities looking to add data to their ‘Share Open Data’ initiative, follow these [instructions](link to using indicator modal to add data) 

For citizens looking to use the Python indicator dashboards, go over to your city’s open data initiative to see what indicators have been configured. 

Clone this [Github Repository](https://github.com/esridc/Indicator-Dashboard) to get a copy of the dashboard scripts we have put together.  

Customize the notebook by providing the relevant initiative id, sign it to ArcGIS with your credentials and make calls to specific functions such as `measure_dashboard()`, `measure_place()` or `measure_boundary()` based on the particular indicator classification and watch the analytics unfold.  

 

 

 

 

 
