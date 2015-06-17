# tapebox API

Three resource paths:
- `/mixtapes`
- `/titles`
- `/users`

## Root `/`

Should return simple informations about the API

### Get API description

#### Request
* Path: `/` 
* Method: `GET`

#### Response

* Status: `200`
* MIME type: `application/json`

Example response:
```
{
  "mixtapes_url": "/mixtapes",
  "titles_url": "/titles",
  "users_url":  "/users"
}
```

## Mixtapes `/mixtapes`

### List all mixtapes
Get a list of the ids of all mixtapes

#### Request
* Path: `/mixtapes`
* Method: `GET`

#### Response

* Status: `200`
* MIME type: `application/json`

## Titles `/titles`

## Users `/users`