This method starts a worker for this wilma user and begins to perform routines that are defined in `routines/` folder with five seconds sleep time.

##### Request details:
* Method: `POST`
* URL: `/api/v1/push`
* Body type: `json`

##### Parameters:
* `server_url`: Wilma Server's url (include the Slug ID if needed)
* `session`: Wilma Server's session cookie value (read more below)
* `iid_key`: FCM Client ID (or as google calls it "Instance ID")
* `routines`: (Optional) Defines routines, which are allowed to be run (note that by setting this parameter, you're saving this setting for this iid_key. Next time when you post without routines, your previous routines will be used. (TL;DR, this parameter is persistent if not defined, previous value will be used from database if not defined)


##### Wilma Session (`session`):
Wilma Session is a cookie (`Wilma2SID=f91a3ffb7ecf9d9db622a485338cb646;`). API needs only cookie's value, nothing else. I recommend using this regex to extract that: `^(.*)Wilma2SID=([^;]+)(.*)$`, and group 2 is the value.

#### Response:
`200 OK`
````
{
    "status": true
}
````

#### Error Response:
i.e. `500 Internal Server error` or `400 Bad Request`
````
{
    "status": false,
    "cause": "Example cause of this error"
}
````

#### Error Response with Wilma:
i.e. `500 Internal Server error` or `400 Bad Request`, which is caused by Wilma error
````
{
    "status": false,
    "cause": "Example cause of this error",
    "wilma": {
        "id": "common-20",
        "message": "Istunnon tunniste ei kelpaa.",
        "description": "Kirjautumiseen käytetty sivu tulee välimuistista tai Wilma on käynnistetty uudelleen.",
        "whatnext": "Ole hyvä ja kirjaudu sisään uudelleen. Jos tämä virhe toistuu usein, ota yhteys oppilaitokseen.",
        "statuscode": 403
    }
}
````