# INTRODUCTION TO SERVICE DESIGN AND ENGINEERING
# FINAL PROJECT
# ## Storage Service

Serves as a middleman between the data sources and other services. Talks with the Local Database Service and Adapter Service and provides the data to other services in the application. Developed using REST architectural style.

Heroku link @ https://storageservices.herokuapp.com/

## Service Endpoints
### 1. GET /introsde/storage/getPersonDetails

This request uses JSON and returns the details of the user along with his health profile information.

[Try](https://storageservices.herokuapp.com/introsde/storage/getPersonDetails)

e.g:

```
{  
   "idPerson":1,
   "name":"Uzoma",
   "lastname":"Chukwudi",
   "birthdate":"1986/05/21",
   "lifeStatus":[  
      {  
         "measure":"weight",
         "value":"65"
      },
      {  
         "measure":"height",
         "value":"1.74"
      },
      {  
         "measure":"steps",
         "value":"6000"
      },
      {  
         "measure":"water",
         "value":"3"
      },
      {  
         "measure":"sleep",
         "value":"7"
      }
   ]
}
```

### 2. GET /introsde/storage/getGoals

This request return the list of the goals and their value in JSON.

[Try](https://storageservices.herokuapp.com/introsde/storage/getGoals/) 

e.g:

```
[  
   {  
      "type":"steps",
      "value":3000,
      "idGoal":1
   },
   {  
      "type":"water",
      "value":3,
      "idGoal":2
   },
   {  
      "type":"sleep",
      "value":8,
      "idGoal":3
   }
]
```

### 3. PUT /introsde/storage/updateHP/1

This request updates the health profile value for the user with the personid=1 and uses JSON.

[Try](https://storageservices.herokuapp.com/introsde/storage/updateHP/1)

Body request e.g: 

```
{ "measureName": "water", "value": "4" }
```

### 5. GET /introsde/storage/getQuoteMotivation

Gets random quote from Quoteondesign API in JSON.

[Try](https://storageservices.herokuapp.com/introsde/storage/getQuoteMotivation)

e.g:

```
{  
   "quote":"Computer design is quite often merely bad design done on a computer. ",
   "author":"Mike Hicks",
   "id":940,
   "permalink":"http://quotesondesign.com/?p=940"
}
```

### 6. GET /introsde/storage/getQuoteMotivation2

Gets random quote from Foresmatic API in JSON.

[Try](https://storageservices.herokuapp.com/introsde/storage/getQuoteMotivation2)

e.g:

```
{  
   "quoteText":"The truth is always exciting. Speak it, then. Life is dull without it. ",
   "senderLink":"",
   "senderName":"",
   "quoteLink":"http://forismatic.com/en/27ca9e6162/",
   "quoteAuthor":"Pearl Buck"
}
```

### 7. GET /introsde/storage/getPicUrl

Fetches link of a recent photo of athletes from Instagram API and uses JSON.

[Try](http://10.218.200.214:5900/introsde/storage/getPicMotivation)

Response e.g:
```
{"picture_url":"https://scontent.cdninstagram.com/t51.2885-15/s640x640/sh0.08/e35/15875755_1280421115314165_1545132837131255808_n.jpg?ig_cache_key=MTQxOTYwNDg3OTkwMjkzMDc2Nw%3D%3D.2"}
```