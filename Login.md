## (_POST_) Login Request

(api_path is the path to API, take a look at this page to find out more)
Path: `api_path`+`/login`

### POST Parameters:
POST parameters can be sent as JSON, form-data, or multipart.
##### Entries:
* `username` - Library Card number
* `password` - Library Card Pin-Code

### Responses:
**NOTE**: These are example responses, all object keys will match, but values below are faked :wink: 
##### Success (200 OK):
````
{
    "status": true,
    "token": "df8900fd-11ff-47a5-96ac-350e002bff96",
    "user": {
        "name": "Developer From Jokela",
        "library_preferences": {
            "full_name": "Developer From Jokela",
            "first_name": "Developer",
            "surname": "From Jokela",
            "address": "Keskustie 1",
            "zipcode": "05400",
            "city": "JOKELA",
            "phone_number": "xxx xxx xxx",
            "email": "info@developerfromjokela.com"
        },
        "kirkes_preferences": {
            "email": "info@developerfromjokela.com",
            "nickname": "developerfromjokela"
        }
    }
}
````

##### Invalid credentials (403 Forbidden):
````
{
    "status": false,
    "cause": "Invalid credentials"
}
````

##### Other error (i.e. 500 Internal Server Error):
````
{
    "status": false,
    "cause": "Weird error happened"
}
````