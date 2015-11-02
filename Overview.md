The QuizApp APIs are exposed using JSON over HTTP.

If the request is invalid or error happens, the server will send error code
through HTTP status code. If the multiple errors happen, the sever can send any
one of them. Below is the status code used:

* 400: Bad request
* 401: Unauthorized
* 403: Forbidden
* 404: Not found