# TeamRU API

All requests must be made by passing a valid LCS token in with the headers.

`<user_id>` is a URL safe base64 encoded string of a user's email address. URL safe means that we substitute `-` instead of `+` and `_` instead of `/` in the standard Base64 alphabet. See [here](https://docs.python.org/3/library/base64.html#base64.urlsafe_b64decode) for more information. 

## /users

### GET
Retrieves all available users in TeamRU. Filter by query parameters.

**Returns:**

Situation | Value | HTTP Code | Type
--------- | ----- | --------- | ----
Success | `{"user_profiles: [ ... ]}` | 200 | `application/json`

### POST
Creates a new user profile.

**Example Request Body:**
```json
{
    "name": "John Doe",
    "user_email": "johndoe@hackru.org",
    "skills": "java, python, flask",
    "prizes": "prize1, prize2, prize2",
    "bio": "Hi there!",
    "github": "https://github.com/<username>"
}
```

**Returns:**

Situation | Value | HTTP Code | Type
--------- | ----- | --------- | ----
Success | `{"message": "User profile successfully created"}` | 201 | `application/json`

## /users/<user_id>

### GET
Retrieves a single user profile.

**Returns:**

Situation | Value | HTTP Code | Type
--------- | ----- | --------- | ----
Success  | `{"_id": "john@gmail.com", "skills": ["java", "python", "flask"], "prizes": ["prize1", "prize2"], "hasateam": false, "name": "John", "potentialteams": ["team1", "team2"}` | 200 | `application/json`
User not found | `{"error": "User not found"}` | 404 | `application/json`

### PUT
Updates a single user profile.

**Example Request Body:**
```json
{
    "name": "John Doe",
    "user_email": "johndoe@hackru.org",
    "skills": "java, python, flask",
    "prizes": "prize1, prize2, prize2",
    "bio": "Hi there!",
    "github": "https://github.com/<username>"
}
```

**Returns:**

Situation | Value | HTTP Code | Type
--------- | ----- | --------- | ----
Success | `{"message": "User profile successfully updated"}` | 200 | `application/json`
User not found | `{"error": "User not found"}` | 404 | `application/json`


## /teams

### GET
Retrieves all available teams in TeamRU. Filter by query parameters.

**Returns:**

Situation | Value | HTTP Code | Type
--------- | ----- | --------- | ----
Success | `{"team_profiles": [ ... ]}` | 200 | `application/json`

### POST
Creates a new team profile.

**Example Request Body:**
```json
{
    "user_email": "test1@gmail.com",
    "token": "fvbnlfjnvfjnvf",
    "name": "team1",
    "desc": "hi, we are a team of two and plan on creating an android app. We are looking for someone who knows java or kotlin",
    "skills": "java, kotlin",
    "prizes": "prize1, prize2",
}
```

**Returns:**

Situation | Value | HTTP Code | Type
--------- | ----- | --------- | ----
Success | `{"message": "Team profile successfully created"}` | 201 | `application/json`

## /teams/<user_id>

### GET
Retrieves a single team profile.

**Returns:**

Situation | Value | HTTP Code | Type
--------- | ----- | --------- | ----
Team profile successfully returned | `{"_id": "team3", "complete": false, "desc": "hi, we are a team of five and plan on creating a web app. we are looking for someone who knows python and flask", "members": ["test1@gmail.com","test2@gmail.com", "test3@gmail.com"], "names": ["test1 test1", "test2 test2", "test3 test3"], "partnerskills": ["python", "flask"], "prizes": ["prize9", "prize8"], "interested", ["k@gmail.com, "ahm@gmail.com"]}` | 200 | ` Application/JSON `

### PUT
Updates a single team profile.

**Example Request Body:**
```json
{
    "user_email": "test1@gmail.com",
    "token": "fvbnlfjnvfjnvf",
    "name": "team1",
    "desc": "hi, we are a team of two and plan on creating an android app. We are looking for someone who knows java or kotlin",
    "skills": "java, kotlin",
    "prizes": "prize1, prize2",
}
```

**Returns:**

Situation | Value | HTTP Code | Type
--------- | ----- | --------- | ----

