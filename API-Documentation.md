## Table of contents:

+ [Experiences](#experiences)
+ [Items](#items)
+ [Itineraries ](#itineraries)

# Experiences

### Get the information about an experience

Example:

```bash
curl -H "Accept: application/json" http://api.jubel.com/experiences/:id 
```

Will return:

```json
{
    "id": 1,
    "path": "Active Nature",
    "name": "Mayas",
    "continent_id": null,
    "country_id": null,
    "season": null,
    "budget": "7000.0",
    "keyword": null,
    "status": "going_on",
    "client": [
    {
        "id": 1,
        "email": "test@example.com",
        "full_name": "Pepe Gomez",
        "first_name": "Pepe",
        "last_name": "Gomez",
        "encrypted_password": "$2a$11$tjqqhtG9YV4/mxx.0xyT9uXZ612cnPsU.dsNzJNgyh2.D62BXyjiK",
        "reset_password_token": null,
        "reset_password_sent_at": null,
        "remember_created_at": null,
        "sign_in_count": 2,
        "current_sign_in_at": "2017-01-09T23:09:58.740Z",
        "last_sign_in_at": "2017-01-09T23:05:39.862Z",
        "current_sign_in_ip": "::1",
        "last_sign_in_ip": "::1",
        "user_type": "customers",
        "country_id": null,
        "city_id": null,
        "continent_id": null,
        "phone": "1231231",
        "date_of_birth": null
    }
    ],
    "guests": [],
    "itinerary_detail": [
    {
        "id": 1,
        "date": "2017-10-02",
        "item_id": 1,
        "time_start": "2000-01-01T12:31:00.000Z",
        "time_end": "2000-01-01T12:36:00.000Z",
        "price": "15.01",
        "image_url": null,
        "reservation_code": null,
        "description": null,
        "payment_status": null,
        "created_at": "2017-01-09T22:35:24.576Z",
        "updated_at": "2017-01-09T22:35:24.576Z"
    },
    {
        "id": 2,
        "date": "2017-11-02",
        "item_id": 2,
        "time_start": "2000-01-01T12:31:00.000Z",
        "time_end": "2000-01-01T12:36:00.000Z",
        "price": "18.01",
        "image_url": null,
        "reservation_code": null,
        "description": null,
        "payment_status": null,
        "created_at": "2017-01-09T22:35:24.586Z",
        "updated_at": "2017-01-09T22:35:24.586Z"
    }
    ],
    "log_notes": null,
    "transportation_notes": null,
    "accomodation_notes": null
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
    "id": 1,
    "name": "Caminata por la playa",
    "continent_id": null,
    "country_id": null,
    "city_id": null,
    "latitude": "1.23",
    "longitude": "1.22",
    "address": "La mejor direccion del mundo",
    "phone": "1817265",
    "item_type": "accomodation",
    "image_url": null,
    "budget": null
}

``` 
# itineraries 

### Get the information about an itinerary

Example:

```bash
curl -H "Accept: application/json" http://api.jubel.com/itineraries/:id
```

Will return:

```json
{
    "id": 1,
    "date": "2017-10-02",
    "item_id": 1,
    "time_start": "2000-01-01T12:31:00.000Z",
    "time_end": "2000-01-01T12:36:00.000Z",
    "price": "15.01",
    "image_url": null,
    "reservation_code": null,
    "description": null,
    "payment_status": null,
    "created_at": "2017-01-09T22:35:24.576Z",
    "updated_at": "2017-01-09T22:35:24.576Z"
}
```