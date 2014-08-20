# Filtering

- Basic filtering (for `/resource`)
  - For resources with text, QSP: `filter_partial_match` - partial match, case insensitive, on all string fields
  - Also allow generic equality filtering, e.g. QSP: `filter_{any_field_on_resource}` - equality only match
  - Should return a 'filtering details object`
- Advanced filtering (for `/resource`)
  - Specialised route: `POST` : `/resource/filter`
  - Inspired by [elastic search filters](http://www.elasticsearch.org/guide/en/elasticsearch/reference/current/query-dsl-filters.html)
  - Posts & returns a 'filter details object`
    - any field accepted
    - basic filter operations:
	  - Combinations (arrays): `and` (default), `or`, `not`
      - Comparisons: 
        - `equal`, `eq`
		- `not_equal`, `not_eq`
		- `less_than`, `lt`
		- `greater_than`, `gt`
        - `less_than_or_equal`, `lteq`
		- `greater_than_or_equal`, `gteq`
	  - Subsets:
	    - `range`
		  - `interval` (Uses regex `/\[(.*),(.*)(\)|\])/` which does not allow for exclusive lower bound)
		  - `from` and `to`
		- `in` (array)
		- `contains` (case insensitive contents match)
		- `starts_with` 
		- `ends_with` 
		- <s>`regex`</s> (is possible, but not implemented in version 3 of Arel.)

## Request

```json
{
    "filter": {
        "site_id": {
            "less_than": "123456",
            "greater_than": "012345",
            "in": [
                1,
                2,
                3
            ],
            "range": {
                "from": 100,
                "to": 200
            }
        },
        "notes": {
            "greater_than_or_equal": "012345",
            "contains": "contain text",
            "starts_with": "starts with text",
            "ends_with": "ends with text",
            "range": {
                "interval": "[123,128]"
            }
        },
        "or": [
            {
                "recorded_date": {
                    "contains": "Hello"
                }
            },
            {
                "file_hash": {
                    "ends_with": "world"
                }
            },
            {
                "duration_seconds": {
                    "eq": 60,
                    "lteq": 70
                }
            },
            {
                "duration_seconds": {
                    "equal": 50,
                    "gteq": 80
                }
            }
        ],
        "and": [
            {
                "duration_seconds": {
                    "not_eq": 40
                }
            },
            {
                "channels": {
                    "eq": 2,
                    "less_than_or_equal": "012345"
                }
            }
        ],
        "not": [
            {
                "duration_seconds": {
                    "not_eq": 140
                }
            },
            {
                "channels": {
                    "eq": 1,
                    "less_than_or_equal": "54321"
                }
            }
        ]
    },
    "sort": {
        "orderBy": "duration_seconds",
        "direction": "desc"
    },
    "paging": {
        "offset": 0,
        "limit": 10
    }
}
```

## Resulting SQL

```SQL
SELECT "audio_recordings".*
FROM "audio_recordings"
WHERE ("audio_recordings"."deleted_at" IS NULL)
  AND "audio_recordings"."site_id" < 123456
  AND "audio_recordings"."site_id" > 12345
  AND "audio_recordings"."site_id" IN (1,
                                       2,
                                       3)
  AND "audio_recordings"."site_id" >= 100
  AND "audio_recordings"."site_id" < 200
  AND "audio_recordings"."notes" >= '012345'
  AND "audio_recordings"."notes" ILIKE '%contain text%'
  AND "audio_recordings"."notes" ILIKE 'starts with text%'
  AND "audio_recordings"."notes" ILIKE '%ends with text'
  AND "audio_recordings"."notes" BETWEEN '123' AND '128'
  AND ((((("audio_recordings"."recorded_date" ILIKE '%Hello%'
           OR "audio_recordings"."file_hash" ILIKE '%world')
          OR "audio_recordings"."duration_seconds" = 60)
         OR "audio_recordings"."duration_seconds" <= 70)
        OR "audio_recordings"."duration_seconds" = 50)
       OR "audio_recordings"."duration_seconds" >= 80)
  AND "audio_recordings"."duration_seconds" != 40
  AND "audio_recordings"."channels" = 2
  AND "audio_recordings"."channels" <= 12345
  AND NOT ("audio_recordings"."duration_seconds" != 140)
  AND NOT ("audio_recordings"."channels" = 1)
  AND NOT ("audio_recordings"."channels" <= 54321)
ORDER BY "audio_recordings"."duration_seconds" DESC LIMIT 10
OFFSET 0
```