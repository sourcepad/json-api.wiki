# Sparse Fieldsets
A client **MAY** request that an endpoint return only specific fields in the response on a per-type basis by including a `fields[TYPE]` parameter.

The value of the `fields` parameter **MUST** be a comma-separated (U+002C COMMA, “,”) list that refers to the name(s) of the fields to be returned.

If a client requests a restricted set of fields for a given resource type, an endpoint **MUST NOT** include additional fields in resource objects of that type in its response.

```http
GET /articles?include=author&fields[articles]=title,body&fields[people]=name HTTP/1.1
Accept: application/vnd.api+json
```
**Note**: The above example URI shows unencoded [ and ] characters simply for readability. In practice, these characters must be percent-encoded, per the requirements [in RFC 3986](https://tools.ietf.org/html/rfc3986#section-3.4).

**Note**: This section applies to any endpoint that responds with resources as primary or included data, regardless of the request type. For instance, a server could support sparse fieldsets along with a `POST` request to create a resource.
##### Basic Request:
```http
GET /articles?include=author HTTP/1.1
```
```http
HTTP/1.1 200 OK
Content-Type: application/vnd.api+json

{
  "data": [{
    "type": "articles",
    "id": "1",
    "attributes": {
      "title": "JSON API paints my bikeshed!",
      "body": "The shortest article. Ever.",
      "created": "2015-05-22T14:56:29.000Z",
      "updated": "2015-05-22T14:56:28.000Z"
    },
    "relationships": {
      "author": {
        "data": {"id": "42", "type": "people"}
      }
    }
  }],
  "included": [
    {
      "type": "people",
      "id": "42",
      "attributes": {
        "name": "John",
        "age": 80,
        "gender": "male"
      }
    }
  ]
}
```

##### Request with `fields` parameter:
```http
GET /articles?include=author&fields[articles]=title,body,author&fields[people]=name HTTP/1.1
```
**Note**: The above example URI shows unencoded `[` and `]` characters simply for readability. In practice, these characters must be percent-encoded, as noted in the base specification.

Here we want `articles` objects to have fields `title`, `body` and `author` only and `people` objects to have `name` field only.
```http
HTTP/1.1 200 OK
Content-Type: application/vnd.api+json

{
  "data": [{
    "type": "articles",
    "id": "1",
    "attributes": {
      "title": "JSON API paints my bikeshed!",
      "body": "The shortest article. Ever."
    },
    "relationships": {
      "author": {
        "data": {"id": "42", "type": "people"}
      }
    }
  }],
  "included": [
    {
      "type": "people",
      "id": "42",
      "attributes": {
        "name": "John"
      }
    }
  ]
}
```
Pay attention to the fact that you have to add a relationship name both in `include` and `fields` (since relationships are fields too), otherwise you’ll get:
```http
GET /articles?include=author&fields[articles]=title,body&fields[people]=name HTTP/1.1
```
```http
HTTP/1.1 200 OK
Content-Type: application/vnd.api+json

{
  "data": [{
    "type": "articles",
    "id": "1",
    "attributes": {
      "title": "JSON API paints my bikeshed!",
      "body": "The shortest article. Ever."
    }
  }],
  "included": [
    {
      "type": "people",
      "id": "42",
      "attributes": {
        "name": "John"
      }
    }
  ]
}
```
**Note**: The above example URI shows unencoded `[` and `]` characters simply for readability. In practice, these characters must be percent-encoded, as noted in the base specification.

---
**Source(s)**:
- http://jsonapi.org/format/#fetching-sparse-fieldsets
- http://jsonapi.org/examples/#sparse-fieldsets