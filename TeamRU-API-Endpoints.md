# TeamRU API

All requests must be made by passing a valid LCS token in with the headers.

**Format:** `{"token": ""}`

## /users

### GET
Retrieves all available users in TeamRU. Filter by query parameters.

**Query Parameters:**
- `limit` [optional] Number of profiles to be returned (when missing, no limit)
- `hasateam` [optional] Only users in teams, or only users not in teams (when missing, return both)

**Returns:**

Situation | Value | HTTP Code | Type
--------- | ----- | --------- | ----
Success | `{"user_profiles: [ ... ]}` | 200 | `application/json`

### POST
Creates a new user profile.

**Example Request Body:**
```json
{
    "user_email": "johndoe@hackru.org",
    "skills": ["java", "python", "flask"],
    "prizes": ["prize1", "prize2", "prize3"],
    "bio": "Hi there!",
    "github": "https://github.com/<username>",
    "interests": ["Blockchain", "Machine Learning"],
    "seriousness": 4
}
```

**Returns:**

Situation | Value | HTTP Code | Type
--------- | ----- | --------- | ----
Success | `{"message": "User profile successfully created"}` | 201 | `application/json`
User already exists | `{"error": "User already exists"}` | 400 | `application/json`

## /users/profile

### GET
Retrieves a single user profile.

**Returns:**

Situation | Value | HTTP Code | Type
--------- | ----- | --------- | ----
Success  | `{"_id": "johndoe@hackru.org", "skills": ["java", "python", "flask"], "prizes": ["prize1", "prize2", "prize3"], "bio": "Hi there!", "github": "https://github.com/<username>", "interests": ["Blockchain", "Machine Learning"], "seriousness": 4, "hasateam": false}` | 200 | `application/json`
User not found | `{"error": "User not found"}` | 404 | `application/json`

### PUT
Updates a single user profile.

**Example Request Body:**
```json
{
    "user_email": "johndoe@hackru.org",
    "skills": ["java", "python", "html", "css"],
    "prizes": ["prize1", "prize2", "prize3"],
    "bio": "Hi there!",
    "github": "https://github.com/<username>",
    "interests": ["Blockchain", "Machine Learning"],
    "seriousness": 5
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
No open teams | `{"message": "No open teams"}` | 400 | `application/json`

### POST
Creates a new team profile.

**Example Request Body:**
```json
{
    "user_email": "test1@gmail.com",
    "name": "team1",
    "desc": "hi, we are a team of two and plan on creating an android app. We are looking for someone who knows java or kotlin",
    "skills": ["java, kotlin"],
    "prizes": ["prize1, prize2"],
}
```

**Returns:**

Situation | Value | HTTP Code | Type
--------- | ----- | --------- | ----
Success | `{"message": "Team profile successfully created"}` | 201 | `application/json`
User not found in TeamRU | `{"message": "User does not exist"}` | 404 | `application/json`
Team name already exists | `{"message": "Team name already exists"}` | 400 | `application/json`
User already belongs to a team | `{"message": "User in a team"}` | 400 | `application/json`

## /teams/<team_id>

### GET
Retrieves a single team profile of the specified team.

**Returns:**

Situation | Value | HTTP Code | Type
--------- | ----- | --------- | ----
Success | `{"_id": "team3", "complete": false, "desc": "hi, we are a team of five and plan on creating a web app. we are looking for someone who knows python and flask", "members": ["test1@gmail.com","test2@gmail.com", "test3@gmail.com"], "skills": ["python", "flask"], "prizes": ["prize9", "prize8"], "outgoing_inv": ["k@gmail.com, "ahm@gmail.com"], "incoming_inv": ["k@gmail.com, "ahm@gmail.com"]}` | 200 | `application/json`
Team does not exist | `{"message": "Team does not exist"}` | 400 | `application/json`
User not in team | `{"message": "User not in team <team_name>"}` | 403 | `application/json`

### PUT
Updates a single team profile of the specified user.

**Example Request Body:**
```json
{
    "user_email": "test1@gmail.com",
    "name": "team1",
    "desc": "hi, we are a team of two and plan on creating an android app. We are looking for someone who knows java or kotlin",
    "skills": "java, kotlin",
    "prizes": "prize1, prize2"
}
```

**Returns:**

Situation | Value | HTTP Code | Type
--------- | ----- | --------- | ----
Success | `{"message": "Team profile successfully updated"}` | 200 | `application/json`
Team does not exist | `{"message": "Team does not exist"}` | 404 | `application/json`
User not in team | `{"message": "User not in team <team_name>"}` | 403 | `application/json`

## /teams/<team_id>/invite

### POST
Send an invite to another team. <team_id> is the team making the invite.

**Example Request Body:**
```json
{
    "name": "team2"
}
```

**Returns:**

Situation | Value | HTTP Code | Type
--------- | ----- | --------- | ----
Success | `{"message": "Success"}` | 200 | `application/json`
Invalid team name | `{"message": "Invalid name"}` | 402 | `application/json`
Team size too big | `{"message": "Team size will be greater than 4"}` | 403 | `application/json`
Team(s) already complete | `{"message": "Team already complete"}` | 405 | `application/json`

## /teams/<team_id>/confirm

### POST
Confirm an invite from another team. <team_id> is the team confirming the invite.

**Example Request Body:**
```json
{
    "name": "team2"
}
```

**Returns:**

Situation | Value | HTTP Code | Type
--------- | ----- | --------- | ----
Success | `{"message": "Success"}` | 200 | `application/json`
Invalid team name | `{"message": "Invalid name"}` | 402 | `application/json`
Team size too big | `{"message": "Team size will be greater than 4"}` | 403 | `application/json`
Team(s) already complete | `{"message": "Team Complete"}` | 405 | `application/json`


## /teams/<team_id>/rescind

### POST
Rescind an invite to another team. <team_id> is the team rescinding the invite.

**Example Request Body:**
```json
{
    "name": "team2"
}
```

**Returns:**

Situation | Value | HTTP Code | Type
--------- | ----- | --------- | ----
Success | `{"message": "Success"}` | 200 | `application/json`
Invalid team name | `{"message": "Invalid name"}` | 402 | `application/json`

## /teams/<team_id>/reject

### POST
Reject an invite from another team. <team_id> is the team rejecting the invite.

**Example Request Body:**
```json
{
    "name": "team2"
}
```

**Returns:**

Situation | Value | HTTP Code | Type
--------- | ----- | --------- | ----
Success | `{"message": "Success"}` | 200 | `application/json`
Invalid team name | `{"message": "Invalid name"}` | 402 | `application/json`

# /matches/<team_id>
Returns matches for a specific team.

Simliar to GET /teams
TBD
