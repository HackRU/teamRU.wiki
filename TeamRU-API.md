# This is a listing of all of TeamRU API.

## /profile

**Method:** GET, POST

```
GET is used to return a profile while POST is used to create and update a profile.
```
``` 
When updating a profile, you should send the old values in addition to the new ones.
```

**Data:** JSON

**Example JSON for POST:**
```
{
    "skills": "java, python, flask",
    "prizes": "prize1, prize2, prize2"
}
```


**Returns:**

Situation | Value | HTTP Code | Type
--------- | ----- | --------- | ----
lcs Validate endpoint failed | ` Invalid request ` | 404 | ` text/plain `

**GET Returns:**

Situation | Value | HTTP Code | Type
--------- | ----- | --------- | ----
User doesn't have a teamBuilder profile  | ` User Not found ` | 401 | ` text/plain `
Profile returned  | ` {"_id": "john@gmail.com", "skills": ["java", "python", "flask"], "prizes": ["prize1", "prize2"], "hasateam": False, "name": "John"} ` | 200 | ` text/plain `


**POST Returns:**

Situation | Value | HTTP Code | Type
--------- | ----- | --------- | ----
Skills not found | ` Required info not found ` | 400 | ` text/plain `
Profile updated successfully | ` Successful update ` | 200 | ` text/plain `
Profile created successfully  | ` Profile created ` | 201 | ` text/plain `
