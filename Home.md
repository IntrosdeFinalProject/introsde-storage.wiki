Welcome to the introsde-storage wiki!

# Storage Service

Storage service is responsible for handling all data related requests. Mainly, this service include persistence and retrieval related tasks. The storage service layer sits on top of databases in order to provide data to all other modules in the application. This module can talk to Local Database Service (SQLite DB) and to external API adapter (Instagram API and Quoteondesign API).

## Endpoints

### GET/Storage/getPicMotivation

https://fathomless-journey-7209.herokuapp.com/introsde/storage/getPicMotivation

**Description**

Gets a link of a random picture from Instagram. Pictures of tags: "fitmotivation", "nordicwalking" , "nordicwalkingwa" , "fitnessquotes_".

**Success response**

Code 200

**Error response**

Code 204

**Response example**

`{ "id": 1719, "author": "Jonathan Ive", "permalink": "http://quotesondesign.com/?p=1719", "quote": "The word design is everything and nothing. The design and the product itself are inseparable." }`
