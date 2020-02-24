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
Profile returned  | ` {"_id": "john@gmail.com", "skills": ["java", "python", "flask"], "prizes": ["prize1", "prize2"], "hasateam": false, "name": "John"} ` | 200 | ` text/plain `


**POST Returns:**

Situation | Value | HTTP Code | Type
--------- | ----- | --------- | ----
Skills not found | ` Required info not found ` | 400 | ` text/plain `
Profile updated successfully | ` Successful update ` | 200 | ` text/plain `
Profile created successfully  | ` Profile created ` | 201 | ` text/plain `


## /start-a-team

**Method:** POST

**Data:** JSON

**Example JSON:**
```
{
    "name": "team1",
    "desc": "hi, we are a team of two and plan on creating an android app. We are looking for someone who knows java or kotlin",
    "skills": "java, kotlin",
    "prizes": "prize1, prize2"
}
```
**Returns:**

Situation | Value | HTTP Code | Type
--------- | ----- | --------- | ----
lcs Validate endpoint failed | ` Invalid request ` | 404 | ` text/plain `
Missing requires information | ` Required info not found ` | 400 | ` text/plain `
User doesn't have a teamBuilder profile | ` Invalid user ` | 403 | ` text/plain `
Team with the same name already exists | ` Invalid name ` | 401 | ` text/plain `
User can't start a team while they are in one already | ` User in a team ` | 402 | ` text/plain `
Team created successfully | ` Success ` | 200 | ` text/plain `