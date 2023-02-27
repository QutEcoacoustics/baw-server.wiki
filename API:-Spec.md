# API: Spec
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

All API requests should have a standard response format. This includes:
 - named `meta` data objects (described in following sections)
   - must contain at least `status` and `message` properties.
 - response `data`, either an array or single object ( [...] | {...} )

```json
{
    "meta": {
        "status": 200,
        "message": "OK"
    },
    "data": []
}
```
### Errors

Errors **must**:

- return an appropriate response code
- return a content type that matches what was requested

APIs may optionally return an 'error details object', which may include links designed to go straight into the page e.g. `<a href="{value}">{key}</a>`:

```json
"error": {
    "details": "You aren't allowed access, but you can get permission",
    "links": { 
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

## \[Experimental\] Data format

All standard API responses are in **JSON**.

However, `#index` (listing) and `#filter` (filter endpoints) also support returning results in **CSV** format.

### Tips for working with CSV:

- No `meta` object is included in the response (only `data`)
- The `disable_paging=true` flag is recommended - though take care when exporting very large datasets
- CSV formats will automatically include content disposition headers and a suggested file name

## Specialized patterns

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
        - Response should include 'delayed response object`, which may include an indication of high load

```json
"delayed_response": {
    "retry_after": 22.0,
    "average_response_time": 13.0,
    "current_average_response_time": 25.0 
}
```

- Sorting (for `/resource`)
    - for query string parameter:
       - `orderBy`=`<field name>`
       - `direction`=`[desc|asc]`
    - Response should include 'sorting details object'

```json
"sorting": {
    "orderBy": "field",
    "direction": "desc"
}
```

- Paging (for `/resource`)
    - for query string parameters (all optional):
       - `page` = `<integer greater than 0>` (default 1)
       - `items` = `<integer greater than 0>` (default 25)
       - `disable_paging` = `<boolean>` (default `false`, mutually exclusive with `page` and `items`)
    - Response should include 'paging details object'

```json
"paging": {
    "page": 1,
    "items": 25,
    "total": 262,
    "max_page": 11,
    "current": "http:\/\/baw.ecosounds.org\/audio_recordings\/filter?items=25&page=1",
    "previous": null,
    "next": "http:\/\/baw.ecosounds.org\/audio_recordings\/filter?items=25&page=2"
}
```

- Projection (for `/resource`)
    - QSP: `projection_exclude`: comma separated list of resource fields (suggestion, not implemented)
    - QSP: `projection_include`: comma separated list of resource fields (suggestion, not implemented)
    - Response should include 'projection details object'

```json
"projection": {
    "include": [
        "(resource field 1)",
        "(resource field 2)"
    ]
}

"projection": {
    "exclude": [
        "(resource field 1)",
        "(resource field 2)"
    ]
}
```

### Grouping

- Grouping
  - In some cases complex representations of a resource need to be represented; this can be done using a nested resource
    - A nested resource is a sub-resource that is accessible via a path hierarchy. 
    - The hierarchy can be cyclical and can travel up or down relations.
  - Grouping of resources _should_ be rare! At time of writing, only one resource needs this definition
  - A grouping can be exposed via specialized route as a nested resource
  - For example: `/resource` can be exposed as `/resource/groups`
  - The `groups` path fragment can be substituted for an appropriate name if needed
  - For _ordered_ group models in a grouped interface the **models** should expose the following custom attributes:
    - `is_latest`
    - `is_original`
    - ...others?
  - Grouped endpoints are _read only_. Thus only the following actions are available:
    - `index`
    - `filter` (exposed as `/resource/groups/filter`)
    - `show` with the following route: `/resource/groups/:group_id`

Example response:
```json
{
    "meta": {
        "status": 200,
        "message": "OK"
    },
    "data": [
        {
             "group A": [ ... ]
        },
        {
             "group B": [ ... ]
        }
    ]
}
```

### Capabilities
Capabilities are defined in the [[API: Capabilties]] document


### [[API: Filtering]]
Arbitrary filter functions are defined in the [[API: Filtering]] document.