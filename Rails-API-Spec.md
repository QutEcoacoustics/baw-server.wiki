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

## Data Types
 - All numbers should be encoded bare (as in `123.346` and not `"123.345"`)
 - All dates should be encoded as strings in the ISO8601 format
   - Offset or Zulu notation should never be omitted
