#### POST api/challenges

Create new challenge to another user. After challenge is created, 2 match will
be created. To get the questions or send result of match, use the api in the
match section.

| Params | Required | Descriptions |
|--------|----------|--------------|
| access_token | YES | User's current access token. |
| category | YES | The category of the challenge. |
| opponent_id | YES | The id of the challenged user. |

**Possible errors**: 400, 401, 403, 404

**Response's example**:

```
{
  "challenge_id" : 1234412
  "your_match_id" : 123412
}
```

#### GET api/challenges

Return list of challenges to which the user is related.

| Params | Required | Descriptions |
|--------|----------|--------------|
| access_token | YES | User's current access token |
| type | NO | The type of challenge, if the its value is 'challenger', list of challenges in which the user is challenger will be returned. If its value is 'challengee', list of challenges in which the user is challenged will be returned. |
| status | NO | The status of the returned challenges. It can be 'done', 'not done' or 'done but still new'. |
| limit | NO | The number of challenge returned. The limit cannot be exceeded than 100. By default, 10 challenges will be returned. |

**Possible errors**: 400, 401

**Response's example**:

```
{
  challenges_id: [ 12345, 678910, ...]
}
```

#### GET api/challenge/:id

Return details information of the challenge.

**Possible errors**: 400, 401

**Response's example**:

```
{
  "challenger_match_id" : 123,
  "challenger_score" : 10,
  "challengee_match_id" : 124,
  "challengee_score" : 20,
  "status" : "done"
}
```
