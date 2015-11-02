#### GET api/categories

Return list of available categories.

No parameter required.

**Possible errors**: none

**Response's example**:

```
{
  "categories": [
    {
      "id" : 1,
      "name" : "math"
    },
    {
      "id" : 2,
      "name" : "history"
    },
    ...
  ]
}
```

#### POST api/matches

Create new match of the specified category. Return the match id as well as the
questions and answers of the match.

| Params | Required | Descriptions |
|--------|----------|--------------|
| category | YES | Category id of the category |
| access_token | YES | Your current access token |

**Possible errors**: 400, 401, 404

**Response's example**:

```
{
  "match_id" : 123456
  "questions" : [
    {
      "description" : "abc def ghiklmn?",
      "image_url" : "someurl.jpg",
      "kind" : 1,
      "score" : 10,
      "answers" : [
        {
          "id" : 1234,
          "value" : "pqrs",
          "is_correct" : true
        },
        {
          "id" : 1235,
          "value" : "wtxz",
          "is_correct" : false
        },
        ...
      ]
    },
    ...
  ]
}
```

#### GET api/matches/:id

Return the details information (list of questions and answers) of the match with
given id. A match can only be access by the user which it is dedicated to.

| Params | Required | Descriptions |
|--------|----------|--------------|
| access_token | YES | Current access token of user |

**Possible errors**: 400, 401, 404

**Response's example**:

```
{
  "questions" : [
    {
      "description" : "abc def ghiklmn?",
      "image_url" : "someurl.jpg",
      "kind" : 1,
      "score" : 10,
      "answers" : [
        {
          "value" : "pqrs",
          "is_correct" : true
        },
        {
          "value" : "wtxz",
          "is_correct" : false
        },
        ...
      ]
    },
    ...
  ]
}
```

#### GET api/match/:id/result

Return result of the match with the specified id.

**Possible errors**: 404

**Response's example**:

```
{
  "score" : 123,
  "time" : 10.2,
  "questions" : [
    {
      "description" : "abc def?",
      "answer" : "ghi",
      "score" : 10,
      "is_correct" : true
    },
    ...
  ]
}
```

#### PATCH api/match/:id

Send the match's result to the server. The user has to send the match id as
well as the access token to server to authenticate.

| Params | Required | Descriptions |
|--------|----------|--------------|
| access_token | YES | The current access token of user |
| match_id | YES | The match id of the match |
| score | YES | Total score of user |
| time | YES | Total time |
| streak | YES | Streak value |
| answers | YES | An array contains answer_id of selected answers of user |

**Possible errors**: 400, 401, 404