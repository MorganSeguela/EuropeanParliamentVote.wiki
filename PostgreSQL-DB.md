# Introduction
To store our data we are using PostgreSQL DB as it has a Liberal Open Source Licence.
The database was created following the [Merise Method](https://en.wikipedia.org/wiki/Merise) which consider 3 stages.
We focus here on each of the three stages that permits to create the DB.

# Conceptual Data Model
## Global View
The first stage relies on the Entity-Relationship. Based on retrieved data we proposed the following CDM.

![Parliamentarians](https://user-images.githubusercontent.com/16230627/213882430-49a7b9fd-7788-4884-ac20-670bca6f5a48.svg)

This image was made with [MOCODO](https://www.mocodo.net/). 

## Entity
In our model, we consider the following entities:
* Country: Corresponds to the country that sent the parliamentarian. 
* Parliamentarian: Only contains main information. It is important to note that seats depends on the date and the parliament. Also, as their political group (european-wide and national-wide) might change overtime, so they have their own entities.
* politicalGroup: Only contains the name, but other columns might be added in the future.
* nationalPoliticalGroup: Only contains the name, but other columns might be added in the future. We did not associated the country with  this entity as it is possible for a Parliamentarian to be independent and the link to its country would be lost.
* Text: Correspond to the amendment/project to be voted.
* Parliament: Contains mostly city and abr where the parliament is in.
* Seat: Permits to draw parliament seats and who use them. Square size permits to give a scale for drawing. Use corresponds to the group of people that sits there.

## Relationship
* represents: A parliamentarian **represents** a country inside the parliament.
* is part of: A parliamentarian **is part of** a political group in the EU parliament. The fact that it might change overtime is not yet taken into account.
* is a member of: A parliamentarian **is a member of** a political group in their country. The fact that it might change overtime is not yet taken into account.
* is in: A seat **is in** and depends on the parliament.
* votes: Parliamentarian's vote for a text. Choice_value is an integer that permits to easily calculate the result. Intention corresponds to the "1st" vote of someone and it might be useful. The link to the seat permits to easily draw the parliament and add the parliament information.