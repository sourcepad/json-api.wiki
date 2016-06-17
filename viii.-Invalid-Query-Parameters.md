# Invalid Query Parameters

The `source` member can also be used to indicate that the error originated from a problem with a URI query parameter, like so:
```http
GET /api/posts/1?include=auther HTTP/1.1
```
```http
HTTP/1.1 400 Bad Request
Content-Type: application/vnd.api+json

{
  "errors": [
    {
      "source": { "parameter": "include" },
      "title":  "Invalid Query Parameter",
      "detail": "The resource does not have an `auther` relationship path."
    }
  ]
}
```
In most cases, JSON API requires the server to return an error when it encounters an invalid value for a JSON API–defined query parameter. However, for API-specific query parameters (i.e. those not defined by JSON API), a server may choose to ignore an invalid parameter and have the request succeed, rather than respond with an error. [API-specific query parameters must contain one non a-z character](http://jsonapi.org/format/#query-parameters).

Other examples of invalid parameters include: `?felds[people]=` (invalid parameter name; should be `fields[people]`) and `?redirect_to=http%3A%2F%2Fwww.owasp.org` (invalid parameter, in this case, a phishing attack), etc.

---
**Source(s):**
- http://jsonapi.org/examples/#error-objects-invalid-query-parameters