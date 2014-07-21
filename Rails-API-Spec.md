# API Spec
The purpose of this specification is to have a public, reliable, non-generated, document that reliably describes the baw-server rest API.

Previous development efforts left the API with redundancy. This spec defines an ideal state the API should strive to achieve.

A full list of available endpoints can be found here: https://github.com/QutBioacoustics/baw-server/wiki/API-Endpoints

# API standards
Inspired by: https://speakerdeck.com/jeremiahlee/good-to-great-api-design-patterns-beyond-rest

## Casing
- All segments of URLs for endpoints should be in `snake_case`
- All querystring parameters should be accepted by the server either in `camelCase` or `snake_case`
- All JSON responses will have their fields encoded in `snake_case`

## Data Types
- All numbers should be encoded bare (as in `123.345` and not `"123.345"`)
- All dates should be encoded as strings in the ISO8601 format
    - Offset or Zulu notation should never be omitted
- Where units are not specified, SI units should be assumed
   - Non-SI units are extremely discouraged

## Naming and routing

- Resources should represent one logical entity
- A base resource should be pluralised (e.g. `audio_events`)
- HATEOAS is encouraged
- Chatty API encouraged
    - Only the following information should be returned:
        - Information directly associated with the resource
        - Links to associated resources
        - Keys to associated resources
    - Exception:
        - if only **one** additional field is needed (other than any relevant keys) it may be included
- Nested resources should be used sparingly
    - Only use nested resources for direct and logical associations
    - Entities with many associations should not be nested (i.e. no/too many logical parent association[s])

## Standard Response format

All API requests should have a standard response format:

```json
{
    // named meta data objects (described in following sections)
    "meta": {
        "status": 200,   // required
        "message": "OK", // required
        ...
    }
    // response data, either an array or single object
    "data" : [...] | {...}
}
```
### Errors

Errors **must**:

- return an appropriate response code
- return a content type that matches what was requested

APIs may optionally return an 'error details object':

```json
"error": {
    "details": "You aren't allowed access, but you can get permission",
    "links": { // designed to go straight into the page in an <a href="{value}">{key}</a>
        "sign in": "...",
        "request permissions": "...",
        "confirm your account": "..."
    }
}
```

## Standard CRUD patterns
Each of the following is implemented by standard on an API endpoint. Exceptions should be denoted.

- `GET` :  `/resource`
    - returns many 'resource' objects
- `GET` : `/resource/{key}`
    - returns a single resource uniquely identified by `key`
- `GET` : `/resource/new`
    - returns a single resource with defaults
- `POST` : `/resource`
    - creates a new resource
    - the newly created resource is returned
- `PUT` : `/resource/{key}`
    - a resource uniquely identified by `key` is updated
    - it is expected the entire resource is sent
    - the updated resource is ???not returned???
- `DELETE` : `/resource/{key}`
    - deletes a resource that is uniquely identified by `key`
    - archiving response statuses TBD

## Specialised patterns

Each of the following is optionally implemented on a standard API endpoint. The implementation should be denoted.

- `PATCH` : `/resource/{key}`
    - Updates a subset of the properties uniquely identified by `key`
- Specialised actions
    - Should be avoided (try using the interfaces below first) as RPC is an anti-pattern
    - Significantly different results may in fact be better represented as a _nested resource_
    - Should take the form `[GET|POST|PUT|DELETE]` : `/resource/[noun|verb]`
- Delayed Response
    - For any sort of endpoint
    - For requests by browsers
        - either leave request open
        - or present with retry html page
    - For API requests
        - Return `retry-after` header
        - Response should include 'delayed response object`

```json
"delayed_response": {
    "retry_after": 22.0,
    "average_response_time": 13.0,
    "current_average_response_time": 25.0 // indicating high load
}
```

- Sorting (for `/resource`)
    - done by querystring
    - standard QSP: `orderBy=field` and `sort=[desc|asc]`
    - Response should include 'sorting details object'

```json
"sorting": {
    "orderBy": "field",
    "sort": "desc"
}
```

- Paging (for `/resource`)
    - QSP: `offset` - zero indexed
    - QSP: `limit`
    - Response should include 'paging details object'

```json
"pagination": {
    "offset": 0,
    "limit": 10,
    "next": "http://host.domain/resource?offset=1&limit=10",
    "previous": "http://host.domain/resource?offset=1&limit=10",
}
```
### Filtering

- Basic filtering (for `/resource`)
    - For resources with text, QSP: `search` - partial match, case insensitive
    - Also allow generic equality filtering, e.g. QSP: `{any_field_on_resource}` - equality only match
    - Should return a 'filtering details object`
- Advanced filtering (for `/resource`)
    - Specialised route: `POST` : `/resource/filter`
    - Posts & returns a 'filter details object`
        - any field accepted
        - basic filter operations:
            - `less_than`, `less_than_or_equal`, `equal`, `greater_than_or_equal` `greater_than`
            - `range` : {`from`, `to`, `interval`}
                - where `interval` has the regex grammar: `/(\(|\[).*,.*(\)|\])/`
            - `contains`, `starts_with`, `ends_with`
            - ???`regex`???
            - `and` (implied) and `or`

```json
"filter": {
    "field": {
        "less_than": "123456",
        "greater_than": "012345"
    },
    "field2": {
        "range": {
            "interval": "(123,]"
        }
    },
    "or": [
        {
            "field3": {
                "contains": "Hello"
            }
        },
        {
            "field3": {
                "ends_with": "world"
            }
        }
    ]
}
```