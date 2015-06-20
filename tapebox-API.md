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

```json
{
  "mixtapes_url": "/mixtapes",
  "titles_url":   "/titles",
  "users_url":    "/users"
}
```

## Mixtapes `/mixtapes`

Fields:
- id (maybe lowercase and space-less title??)
- title
- description
- list of titles

### List all mixtapes
Get a list of the ids of all mixtapes

#### Request
* Path: `/mixtapes`
* Method: `GET`

#### Response

* Status: `200`
* MIME type: `application/json`

```json
[
  "coders-flow",
  "hiphop",
  "lovesongs",
  "punk-and-rock"
]
```

### Get a mixtape
Get a specific mixtape object.

#### Request
* Path: `/mixtapes/{mixtape_id}`
* Method: `GET`
* Path Parameters
  * `mixtape_id` (type:`string`)

#### Response

* Status: `200`
* MIME type: `application/json`

```json
{
  "id": "coders-flow",
  "name": "Coders Flow",
  "description": "A tape for getting things done.",
  "titles": [
    "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855",
    "d73bd98a0e795a855445c42cf9523fa77abb2338835721f0ba854157e47df8d2",
    "cd1437f0f7d437ea9c1f713b4f227010976454ad54efc0c2a226ac5fedcd54d8",
    "205c729d2472f3bc6b5caffb060a6778db3fe366f45cce2a5bd0ff63ff092a7f"
  ]
}
```

### Create a mixtape
Creates a new mixtape

#### Request

* Path: `/mixtape`
* Method: `POST`
* Parameters: 
  * `title` (type:`string`)
  * `description` (type: `string`, optional)

#### Response

* Status: `201`
* Headers
  * `Location=/mixtapes/{mixtape_id}`

### Access a shared mixtape
Listen to a mixtape via a shared link. Without begin authenticated. 

#### Request

* Path: `/mixtape/shared/{id}`
* Method: `GET`
* Path Parameters: 
  * `id` (type:`string`)

#### Response

* Status: `200`
* Content: ???

## Titles `/titles`

Fields:
- id (using `sha256` in examples. Should also be the filename. Good idea??)
- title
- interpret
- album title
- format (or should we normalize it to somewhat??)

## Users `/users`
We really need a way to authenticate. What would be the easiest way for the beginning??