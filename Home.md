Welcome to the introsde-adapter wiki!

# Adapter Service

Adapter service links an application to the outside world in terms of data. This layer extracts, fetches data from various different data sources - external APIs (Quoteondesign API and Instagram API). 

## Endpoints

### GET/Adapter/getPictureUrl

https://nameless-shelf-4839.herokuapp.com/introsde/adapter/getPictureUrl

**Description**

Gets a link of a random picture from Instagram. Pictures of tags: "fitmotivation", "nordicwalking" , "nordicwalkingwa" , "fitnessquotes_".

**Success response**

Code 200

**Error response**

Code 204

**Response example**
   
`{`
  `"low_resolution_url": "https://scontent.cdninstagram.com/hphotos-xpa1/t51.2885-15/s320x320/e35/12558271_1011850325524129_642408832_n.jpg",`
  `"standard_resolution_url": "https://scontent.cdninstagram.com/hphotos-xpa1/t51.2885-15/s640x640/sh0.08/e35/12558271_1011850325524129_642408832_n.jpg",`
  `"link_instagram": "https://www.instagram.com/p/BAligEezOq8/",`
  `"random_tag": "nordicwalkingwa"`
`}`
 

### GET/Adapter/getQuote

https://nameless-shelf-4839.herokuapp.com/introsde/adapter/getQuote

**Description**

Gets a  random quote from Quoteondesign API. The choice of Quoteondesign API due to its free use without any shortage, this service is just an example of quote service API, later can be changed to health related quote service.

**Success response**

Code 200

**Error response**

Code 204

**Response example**

`{`
  `"id": 1719,`
  `"author": "Jonathan Ive",`
  `"permalink": "http://quotesondesign.com/?p=1719",`
  `"quote": "The word design is everything and nothing. The design and the product itself are inseparable."`
`}`
  