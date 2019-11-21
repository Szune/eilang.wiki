# modu http
## Functions
#### http::get(string url, string headers)
Sends a GET request to the specified URL with the specified headers and returns the response content as a string.

Example:
```eilang
var result = http::get("http://", "Authorization: Bearer <token>");
println(result);
```

#### http::post(string url, string headers, string content)
Sends a POST request to the specified URL with the specified headers and content.
Returns the response content as a string.

Example:
```eilang
var result = http::post("http://", "Authorization: Bearer <token>", '{"payload": 10}');
println(result);
```
