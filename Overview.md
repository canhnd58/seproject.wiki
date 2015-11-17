The QuizApp APIs are exposed using JSON over HTTP.

##Structure

The APIs currently contain 3 parts:
- [User API](https://github.com/canhnd58/seproject/wiki/User-API)
- [Match API](https://github.com/canhnd58/seproject/wiki/Match-API) 
- [Challenge API](https://github.com/canhnd58/seproject/wiki/Challenge-API)

##Request's format
**_Not implement yet_**

##Response's format

The server will send request which contains status code (indicate if the request is success) in HTTP header 
and the resources serializing to json in the body.

List of status codes is given below.

Status code | Name | Description
------------|------|------------
200 | OK | Successfully
201 | Created | The request has been fulfilled and resulted in a new resource being created.
400 | Bad request | The server cannot process the request due to malformed request syntax.
401 | Unauthorized | The server refusing to process the request due to authentication failure. 
403 | Forbidden | The server refusing to process the request as it violates the game's rules.
404 | Not found | The requested resource could not be found.

*Note*: If multiple error happens, server can send any one of them.

For more details on how server reacts to particular scenarios, see ```quizapp_server/test/controllers/api/*```