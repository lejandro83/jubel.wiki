## Table of contents:

+ [Activity](#activity)
+ [Day](#day)
+ [Trip](#trip)

# Activity

### Get the information about an activity

Example:

```bash
curl -H "Accept: application/json" http://api.jubel.com/activity/:id 
```

Will return:

```json
{
    "id" : "9",
	"name" : "Chichenitza",
	"start_time" : "12:45",
	"end_time" : "15:45",
	"location":
	[
	{
		"latitude" : "1.33",
		"longitude" : "0.123"
	}
	],
	"activity_type" : "drinks",
	"phone_number" : "811232124",
	"email" : "test@email.com",
	"address" : "Camino de chichenitza",
	"reservation_code" : "76Q9FF"
}

```
# Day

### Get the information about a day

Example:

```bash
curl -H "Accept: application/json" http://api.jubel.com/day/:id 
```

Will return:

```json
{
    "id" : "17",
	"date" : "09/12/2017",
	"activities" :
	[
	{
		"name" : "Chichenitza",
		"start_time" : "12:45",
		"end_time" : "15:45",
		"location":
		[
		{
			"latitude" : "1.33",
			"longitude" : "0.123"
		}
		],
		"activity_type" : "drinks",
		"phone_number" : "811232124",
		"email" : "test@email.com",
		"address" : "Camino de chichenitza",
		"reservation_code" : "76Q9FF"
	},
	{
		"name" : "Museo Acuático",
		"start_time" : "1:45",
		"end_time" : "17:00",
		"location":
		[
		{
			"latitude" : "0.33",
			"longitude" : "2.123"
		}
		],
		"activity_type" : "culture",
		"phone_number" : "8113401842",
		"email" : "test@email.com",
		"address" : "Juan I. Ramon 9345 Colonia Centro",
		"reservation_code" : "4413G"
	}
	]
}
``` 
# Trip

### Get the information about a trip

Example:

```bash
curl -H "Accept: application/json" http://api.jubel.com/trip/:id
```

Will return:

```json
{
    "id" : "11",
	"days" :
	[
	{
		"date" : "09/12/2017",
		"activities" :
		[
		{
			"name" : "Chichenitza",
			"start_time" : "12:45",
			"end_time" : "15:45",
			"location":
			[
			{
				"latitude" : "1.33",
				"longitude" : "0.123"
			}
			],
			"activity_type" : "drinks",
			"phone_number" : "811232124",
			"email" : "test@email.com",
			"address" : "Camino de chichenitza",
			"reservation_code" : "76Q9FF"
		},
		{
			"name" : "Museo Acuático",
			"start_time" : "1:45",
			"end_time" : "17:00",
			"location":
			[
			{
				"latitude" : "0.33",
				"longitude" : "2.123"
			}
			],
			"activity_type" : "culture",
			"phone_number" : "8113401842",
			"email" : "test@email.com",
			"address" : "Juan I. Ramon 9345 Colonia Centro",
			"reservation_code" : "4413G"
		},
		{
			"date" : "09/12/2017",
			"activities" :
			[
			{
				"name" : "Chichenitza",
				"start_time" : "12:45",
				"end_time" : "15:45",
				"location":
				[
				{
					"latitude" : "1.33",
					"longitude" : "0.123"
				}
				],
				"activity_type" : "drinks",
				"phone_number" : "811232124",
				"email" : "test@email.com",
				"address" : "Camino de chichenitza",
				"reservation_code" : "76Q9FF"
			},
			{
				"name" : "Museo Acuático",
				"start_time" : "1:45",
				"end_time" : "17:00",
				"location":
				[
				{
					"latitude" : "0.33",
					"longitude" : "2.123"
				}
				],
				"activity_type" : "culture",
				"phone_number" : "8113401842",
				"email" : "test@email.com",
				"address" : "Juan I. Ramon 9345 Colonia Centro",
				"reservation_code" : "4413G"
			}
			]
		}

```