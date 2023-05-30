# Filling the database

To fill the database, we consider 3 different steps: gather data, transform them and upload them in the DB.

## Gather data
Data are retrieved from the European Parliament website. However, different data are available in different places and sometime available for a limited amount of time.

### European Parliament Plan

One data visualization idea is to represent vote results according to one European Parliament plan (Brussels or Strasbourg). 

First, we gather seats placement in the European Parliament Interactive plan for [Brussels](https://www.europarl.europa.eu/erpl-public/hemicycle/index.htm?lang=en&loc=bru#) and [Strasbourg](https://www.europarl.europa.eu/erpl-public/hemicycle/index.htm?lang=en&loc=str#)
This will permits to draw each parliament.

Then, we gather which parliamentarian is on which seat. To do so, we first used the European Parliament PDF plan. In fact, I was not sure that the Interactive Plan would update depending on which parliamentarian is present or not. A future version of this program will only use the interactive plan as it permits to also retrieve parliamentarian ID for a seat. 
PDF plans are available for [Brussels](https://www.europarl.europa.eu/sedcms/pubfile/HEMICYCLE/PLAN_BRU.pdf) and [Strasbourg](https://www.europarl.europa.eu/sedcms/pubfile/HEMICYCLE/PLAN_STR.pdf)

### Parliamentarian Information

Parliamentarian Information are available [here](https://www.europarl.europa.eu/meps/en/full-list/xml/). It gather all actual Parliamentarian, but has no historic to retrieve information of previous Parliamentarian. This XML file, contains Parliamentarian ID, name, surname, country and their Political Groups.

### Votes

To Retrieve text/amendment that has been vote during a session, we have to retrieve the session minute. So we get the planning of passed sessions [here](https://www.europarl.europa.eu/plenary/en/votes.html?tab=votes), and extract URL to the XML minute file.

Based on this XML file, we can retrieve vote content, there is many different content, like votes about Planning (at the start of each weekly session), a text and its amendment.

In this version, we only retrieve URL to texts, and the title of these amendments and text.
(In the future, I would like to retrieve the text content to make it easier to search  for a vote. 

Finally, in the Minute XML, we retrieve the detail of vote result, so we can have each vote from each parliamentarian for each content.

## Transform data

The transformation step has to extract data and join data between plan, parliamentarian and vote. This step permits to make data ready to be added in the DB.

### Parliamentarian Information

Here, we transform country and political groups of each parliamentarian into an index as it is created in the DB. To do so, we retrieve their value from the DB, or if it is not in the DB, then we add a new value to the index.

Also, we join data from parliamentarian and the plan (which only contains parliamentarian names). We run a program that compares full name from Parliamentarian List, and the name on the plan. If it matches, it is written in success file, and in fail file otherwise. However, the result has to be checked. 
(In the future, as we would gather these data from the website, we will not have to check this as we would already have parliamentarian ID)

### Vote information

In this part of transformation, we replace text by their reference, and minutes by their id. We finally retrieve timestamp of votes in the file. 

## Upload data

The last part is to fill the database. The transformation step permitted to prepare data to make it easy to write in DB. However, before writing all the data, we check that for each vote all parliamentarian are in the database and has a seat in the same time. if this is the case, the vote is uploaded in DB, and written in a fail file otherwise, so we can found why.

If everything is fine, all data are uploaded in the DB.







