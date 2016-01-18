Welcome to the introsde-storage wiki!

# Storage Service

Storage service is responsible for handling all data related requests. Mainly, this service include persistence and retrieval related tasks. The storage service layer sits on top of databases in order to provide data to all other modules in the application. This module can talk to Local Database Service (SQLite DB) and to external API adapter (Instagram API and Quoteondesign API).

## Endpoints

### GET/Storage/getPicMotivation

https://fathomless-journey-7209.herokuapp.com/introsde/storage/getPicMotivation

**Description**

Gets a link of a random picture from Instagram. Pictures of tags: "fitmotivation", "nordicwalking" , "nordicwalkingwa" , "fitnessquotes_".

**Content type**

APPLICATION_JSON

**Success response**

Code 200

**Error response**

Code 204

**Response example**

`{
  "picture_url": "https://scontent.cdninstagram.com/hphotos-xpa1/t51.2885-15/s640x640/sh0.08/e35/12558271_1011850325524129_642408832_n.jpg"
}`


### GET/Storage/getQuoteMotivation

https://fathomless-journey-7209.herokuapp.com/introsde/storage/getQuoteMotivation

**Description**

Gets a random motivational quote. 

**Content type**

APPLICATION_JSON

**Success response**

Code 200

**Error response**

Code 204

**Response example**

`{ "quote": "The word design is everything and nothing. The design and the product itself are inseparable." }`


### GET/Storage/getPersonDetails

https://fathomless-journey-7209.herokuapp.com/introsde/storage/getPersonDetails

**Description**

Getting person details 

**Content type**

APPLICATION_JSON

**Success response**

Code 200

**Error response**

Code 204

**Response example**

`{`
  `"idPerson": 1,`
  `"name": "Anastasiia",`
  `"lastname": "Karpenko",`
  `"birthdate": "1986/05/21",`
  `"lifeStatus": [`
    `{`
      `"measure": "weight",`
      `"value": "68"`
    `},`
    `{`
      `"measure": "height",`
      `"value": "1.74"`
    `},`
    `{`
      `"measure": "steps",`
      `"value": "3000"`
    `},`
    `{`
      `"measure": "water",`
      `"value": "8"`
    `}`
  `]`
`}`

### PUT/Storage/updateHP/{idPerson}

https://fathomless-journey-7209.herokuapp.com/introsde/storage/updateHP/1

**Description**

Updating healthprofile measures of a person (with id=1, the only one person - user of the app)

**Content type**

APPLICATION_JSON

**Success response**

Code 200

**Error response**

Code 204

**Body example**

` {`
      `"measureName": "steps",`
      `"value": "3000"`
    `}`

**Response example**

`{`
  `"idPerson": 1,`
  `"name": "Anastasiia",`
  `"lastname": "Karpenko",`
  `"birthdate": "1986/05/21",`
  `"lifeStatus": [`
    `{`
      `"measure": "weight",`
      `"value": "68"`
    `},`
    `{`
      `"measure": "height",`
      `"value": "1.74"`
    `},`
    `{`
      `"measure": "steps",`
      `"value": "3000"`
    `},`
    `{`
      `"measure": "water",`
      `"value": "8"`
    `}`
  `]`
`}`

### GET/Storage/getGoals

https://fathomless-journey-7209.herokuapp.com/introsde/storage/getGoals

**Description**

Reading all the goals

**Content type**

APPLICATION_JSON

**Success response**

Code 200

**Error response**

Code 204

**Response example**

`[`
  `{`
    `"type": "steps",`
    `"value": 3000,`
    `"idGoal": 1`
  `},`
  `{`
    `"type": "water",`
    `"value": 3,`
    `"idGoal": 2`
  `}`
`]`


### PUT/Storage/updateGoal

https://fathomless-journey-7209.herokuapp.com/introsde/storage/updateGoal

**Description**

Updating the goal

**Content type**

APPLICATION_JSON

**Success response**

Code 200

**Error response**

Code 204

**Body example**

`{`
  `"type": "steps",`
  `"value": 3000,`
  `"idGoal": 1`
`}`


**Response example**

`{`
  `"type": "steps",`
  `"value": 3000,`
  `"idGoal": 1`
`}`