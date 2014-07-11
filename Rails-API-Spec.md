# API Spec
The purpose of this specification is to have a public, reliable, non-generated, document that reliably describes  the baw-server rest API.

Previous development efforts left the API with redundancy. This spec defines an ideal state the API should strive to achieve.

# API standards
## Casing
 - All segments of URLs for endpoints should be in `snake_case`
 - All querystring parameters should be accepted by the server either in `camelCase` or `snake_case`
 - All JSON responses will have their fields encoded in `snake_case`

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
 - Standard CRUD is done with the following
   - `GET` :  `/resource`
     - returns many 'resource' objects
   - `GET` : `/resource/key`
     - returns a single resource uniquely identified by `key`
   - `POST` : `/resource`
     - creates a new resource
     - the newly created resource is returned
   - `PUT` : `/resource/key`
     - a resource uniquely identified by `key` is updated
     - it is expected the entire resource is sent
     - the updated resource is ???not returned???
   - `DELETE` : `/resource/key`
     - deletes a resource that is uniquely identified by `key`
     - archiving response statuses TBD
 - Specialised patterns
   - `PATCH` : `/resource/key`
     - Updates a subset of the properties uniquely identified by `key`
   - Sorting (for `/resource`)
     - done by querystring
     - standard QSP: `orderBy=field` and `sort=[desc|asc]`
   - Paging (for `/resource`)
     - QSP: `offset` - zero indexed
     - QSP: `limit`
     - Response should be wrapped in 'paging details object'
         ```json
"pagination": {
   
}
```

 

## Data Types
 - All numbers should be encoded bare (as in `123.346` and not `"123.345"`)
 - All dates should be encoded as strings in the ISO8601 format
   - Offset or Zulu notation should never be omitted
