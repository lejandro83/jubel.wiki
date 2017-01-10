## Table of contents:

+ [Experiences](#experiences)
+ [Items](#items)
+ [Itinerary ](#itinerary)

# Experiences

### Get the information about an experience

Example:

```bash
curl -H "Accept: application/json" http://api.jubel.com/experiences/:id 
```

Will return:

```json
{  
   "accomodation_notes":null,
   "budget":"7000.0",
   "client":[  
      {  
         "city_id":null,
         "continent_id":null,
         "country_id":null,
         "current_sign_in_at":"2017-01-09T16:42:30.257Z",
         "current_sign_in_ip":"::1",
         "date_of_birth":null,
         "email":"test@example.com",
         "encrypted_password":"$2a$11$CkS6pLp.oubQurqW0Wi/7./8RiH8PAHyIAVTYLTGM69lb0U9QTaKS",
         "first_name":"Pepe",
         "full_name":"Pepe Gomez",
         "id":1,
         "last_name":"Gomez",
         "last_sign_in_at":"2017-01-09T16:42:30.257Z",
         "last_sign_in_ip":"::1",
         "phone":"1231231",
         "remember_created_at":null,
         "reset_password_sent_at":null,
         "reset_password_token":null,
         "sign_in_count":1,
         "user_type":"customers"
      }
   ],
   "continent_id":null,
   "country_id":null,
   "guests":[  

   ],
   "id":1,
   "itinerary_detail":[  
      {  
         "created_at":"2017-01-09T16:41:05.896Z",
         "date":"2017-10-02",
         "description":null,
         "id":1,
         "image_url":null,
         "item_id":1,
         "payment_status":null,
         "price":"15.01",
         "reservation_code":null,
         "time_end":"2000-01-01T12:36:00.000Z",
         "time_start":"2000-01-01T12:31:00.000Z",
         "updated_at":"2017-01-09T16:41:05.896Z"
      },
      {  
         "created_at":"2017-01-09T16:41:05.906Z",
         "date":"2017-11-02",
         "description":null,
         "id":2,
         "image_url":null,
         "item_id":2,
         "payment_status":null,
         "price":"18.01",
         "reservation_code":null,
         "time_end":"2000-01-01T12:36:00.000Z",
         "time_start":"2000-01-01T12:31:00.000Z",
         "updated_at":"2017-01-09T16:41:05.906Z"
      }
   ],
   "keyword":null,
   "log_notes":null,
   "name":"Mayas",
   "path":"Active Nature",
   "season":null,
   "status":"going_on",
   "transportation_notes":null
}

```
# Items

### Get the information about an item

Example:

```bash
curl -H "Accept: application/json" http://api.jubel.com/items/:id 
```

Will return:

```json
{  
   "address":"La mejor direccion del mundo",
   "budget":null,
   "city_id":null,
   "continent_id":null,
   "country_id":null,
   "id":1,
   "image_url":null,
   "item_type":"accomodation",
   "latitude":"1.23",
   "longitude":"1.22",
   "name":"Caminata por la playa",
   "phone":"1817265"
}
``` 
# Itinerary 

### Get the information about an itinerary

Example:

```bash
curl -H "Accept: application/json" http://api.jubel.com/itinerary/:id
```

Will return:

```json
{  
   "created_at":"2017-01-09T16:41:05.896Z",
   "date":"2017-10-02",
   "description":null,
   "id":1,
   "image_url":null,
   "item_id":1,
   "payment_status":null,
   "price":"15.01",
   "reservation_code":null,
   "time_end":"2000-01-01T12:36:00.000Z",
   "time_start":"2000-01-01T12:31:00.000Z",
   "updated_at":"2017-01-09T16:41:05.896Z"
}
```