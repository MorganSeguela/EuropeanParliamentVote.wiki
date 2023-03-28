# Introduction
To store our data we are using PostgreSQL DB as it has a Liberal Open Source Licence.
The database was created following the [Merise Method](https://en.wikipedia.org/wiki/Merise) which consider 3 stages.
We focus here on each of the three stages that permits to create the DB.

# Conceptual Data Model
## Global View
The first stage relies on the Entity-Relationship. Based on retrieved data we proposed the following CDM.

![Parliamentarians](https://user-images.githubusercontent.com/16230627/227993001-4f3a4ab4-8d3f-44eb-a477-d3574a59c318.svg)

This image was made with [MOCODO](https://www.mocodo.net/). 

## Entity
* Parliamentarian - Only contains main information. It is important to note that seats depends on the date and the parliament. Also, as their political group (european-wide and national-wide) might change overtime, so they have their own entities.
- Country - Country that sent the parliamentarian. We do not consider mandates yet.
- PoliticalGroup: Only contains the name, but other columns might be added in the future (start-end of membership).
- NationalPoliticalGroup: Only contains the name, but other columns might be added in the future. We did not associate the country with  this entity as it is possible for a Parliamentarian to be independent and the link to its country would be lost.
* Votes - vote given by a parliamentarian to a content (Report, amendment, and so on)
- VoteInformation - contain information about the vote (amendment, planning, and so on)
- Minutes - minutes of votes of the day, and the url that links to it.
- Text - text information (reference, name and url to the text). It is not in voteContent as a text might have multiple amendments.
* Seat - Permits to draw parliament seats and who use them. Use corresponds to the group of people that sits there.
* parliament - contains main information about parliament

## Relationship
* represents - A parliamentarian **represents** a country inside the parliament.
* is part of - A parliamentarian **is part of** a political group in the EU parliament. The fact that it might change overtime is not yet taken into account.
* is member of - A parliamentarian **is a member of** a political group in their country. The fact that it might change overtime is not yet taken into account.
- gives - Parliamentarian **gives** their vote to a content.
* concerns - Votes **concerns** a Report,, ammendment and so on.
* contains - When a text is voted, it **contains** amendments.
* recorded in - Each vote is **recorded in** a minutes or "Procès-Verbal" 
* choose - A parliamentarian finally **choose** to vote for, against or abstain to a content.
* intention: a parliamentarian has an **intention** to vote for, against or abstain
- sits on - A parliamentarian **sits on** a seat. 
- is in - A seat **is in** and depends on the parliament.


# Logical Data Model

## Merise Rules used
Based on the Conceptual Data Model, we apply Merise rules:
- 1-N association: The 1 side entity sends its Primary Key to the N side entity.
- N-N association: A new table is created for this association.

## Proposed Model
This result in the following LDM.
![MLD_european_parliament drawio](https://user-images.githubusercontent.com/16230627/228221988-563bf563-8ba9-4daf-aa1a-38b1ec68b8e7.svg)


# Physical Data Model

The database creation follows this model, and is translated in the creation file in DB directory.

