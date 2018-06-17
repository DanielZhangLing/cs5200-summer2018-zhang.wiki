# Project Proposal:
## Problem Statement:
When I go travelling. I always want to find a website that can share others' experience, and give me some novel ideas. There might be some cafe or places of interest people usually don't know. At the same time, writing stories about your trip is a good way to record your life. Actually, there's some websites could do this already. But what I want is people can also own their business on this website. I really hope there's a website can contain all of these features. 
## Proposed Solution:
The website is going to be called ZipStory. At here, you can zip all your travel stories. Making your life a story that never end! At the same time, if you register to be a business owner, you can also make money at the same time by creating some post sharing offering your service.
## Potential Domain Object:
### Spot: 
A page showing the information of a page like rank and wiki page. it will also link to the deals and stories page related to this spot.
#### RelationShips: 
A spot page contains multiple story pages. A spot page contains multiple deal pages.
### Story:
A story page is a page showing a story related to a spot like Boston. People can add it to favorite, add reviews and choose how much they like the story.
#### RelationShips: 
A story page can only related to one spot page. A story page can contain multiple reviews.
### Deal: 
A deal page is a page showing a service or a tour provided by a merchant. You can also give comments and feedback on that. The mainly difference is you can only post this is you are a merchant.
#### RelationShips: 
A deal page can only related to one spot page. A deal page can contain multiple reviews.
For all these individual domains, you need to enter from a homepage. For example, story's homepage will list all the stories recently. You can click to check details.
## Potential Human Users:
### User:
#### Goals the User Could Accomplish:
* Post a story
* Add stories to favorite stories
* Give reviews
* Check other users' profile
* Check all his reviews
#### Relationships with other domain objects:
* A user can add a story to his favorite
* A user can post a story
#### Relationships with other users:
* A user is a parent of a merchant class
* A user can add other merchants' idea to his favorite
### Merchant:
#### Goals the Merchant Could Accomplish:
* Post a story
* Post a deal
* Add stories or deals to favorite
* Check all the deals posted
#### Relationships with other domain objects:
* A merchant can post a deal
* A merchant can add a deal to his favorite
#### Relationships with other users:
* A merchant is also a user. So it has all the basic features.
* A merchant can add other users' stories to his favorite.
### Admin:
#### Goals the Merchant Could Accomplish:
* delete a user
* delete a story posted by a user
* delete a review posted by a user
* delete a deal posted by a merchant
#### Relationships with other domain objects:
* can edit all the story or deal pages.
* can remove any of of the story or deal pages.
#### Relationships with other users:
* A admin is also a kind of user. So it has all the basic features.
* A admin can delete other users' accounts
## API:
### [GeoGame](http://www.geonames.org/):
It's an api provide briefly information about all kinds of spot around the world. The text description is a little too short.
### [WiKiAPI](https://www.mediawiki.org/wiki/API:Main_page):
It's wiki's API, I use it as an extension to get more details about a spot according the information of the first API.
### [Sygic](https://travel.sygic.com/en/b2b):
It's also an attractions and travel API. But it charges for more details info. So put here as a substitution.
## [UML]()