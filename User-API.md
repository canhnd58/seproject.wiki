#### POST api/users/session

Login to web service. You must provide provider and access token. After
receiving the request, server will check if the access token is valid. If it is,
the server will send link to user in Location header of the response.

| Params | Required | Descriptions |
|--------|----------|--------------|
| provider | YES | Currently only support 'facebook' |
| access_token | YES | The access token got from Facebook |

**Possible errors**: 400, 401

#### DELETE api/users/session

Logout from app. After that, any request made with your given access token is
invalid.

| Params | Required | Descriptions |
|--------|----------|--------------|
| access_token | YES | Your current access token |

**Possible errors**: 400, 401

#### GET api/users/:id

Retrieve informations about user with corresponding id. You can specify the
infos you want to get using 'fields' query parameter. If 'fields' parameters is
empty, then all the informations will be returned.

| Params | Required | Descriptions |
|--------|----------|--------------|
| fields | NO | List of information you want to get, separated by comma |

**Possible errors**: 400, 404

**Response's example**:

```
{
  "name" : "hgminh",
  "avatar" : "yurnero.jpg"
  "raing" : 6000,
  "highscore" : 100,
  "exp" : 50000,
  "accuracy" : 10.0,
  "speed" : 10.0,
  "versatility" : 10.0,
  "diligence" : 10.0,
  "impressiveness" : 10.0
}
```

#### POST api/user/:id/friends

Send list of facebook_id of friends to server.

| Params | Required | Descriptions |
|--------|----------|--------------|
| access_token | YES | User's access token |
| friends | YES | List of facebook id of user's friends |

**Possible errors**: 400, 401, 404

#### GET api/user/:id/friends

Get list of friends of the specified user.

| Params | Required | Description |
| access_token | YES | User's current access token |

**Possible errors**: 400, 401, 404

**Response's example**:

```
{
  "friends" : [
    {
      "name" : "canhzz",
      "avatar" : "crystal_maiden.jpg",
      "win" : 1,
      "lose" : 0,
      "status" : "challenging" // TODO specify
      "challenge_id" : 123456
    },
    ...
  ]
}
```

#### GET api/user/:user_id/friend/:friend_id

Get the mutual information between user with user_id and user with friend_id.

**Possible errors**: 400, 404

**Response's example**:

```
{
  "win" : 10,
  "lose" : 3,
  "status" : 'challenge' // TODO
}
```

#### PATCH api/user/:id

Change user's information.

| Params | Required | Descriptions |
|--------|----------|--------------|
| access_token | YES | User's current access token |
| name | NO | New name |
| avatar | NO | New avatar |

**Possible errors**: 400, 401, 403