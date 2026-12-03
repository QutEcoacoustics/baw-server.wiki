A **child association** is a one-to-many relationship from the resource you are filtering. For example, an audio event has many verifications (`verifications`), many taggings (`taggings`, or `audio_events_tags`) and many comments (`audio_event_comments`).

A **parent association** is the other direction: many-to-one. For example, an audio event has one audio recording, which has one site. The dotted notation on parent associations (`sites.name`, `audio_recordings.recorded_date`) is not affected by this page and is not deprecated.

To filter by child associations, use [scopes](#scopes). The dotted notation on child associations is [deprecated](#deprecated-dotted-notation-on-child-associations). It was never designed to work on child associations: it is confusing and often produces incorrect results. See also [#1076](https://github.com/QutEcoacoustics/baw-server/issues/1076).

## Scopes

A scope applies a filter to the child rows of each parent, and tests whether **any**, **none** or **all** of those child rows match it. All conditions inside one scope are tested against the **same child row**.

### Syntax

```json
{
  "<child association name>": {
    "<any | none | all>": <filter>
  }
}
```

For example, audio events with a verification by user 14 that is a `skip` for tag 5 or 6:

```json
POST /audio_events/filter

{
  "filter": {
    "verifications": {
      "any": {
        "creator_id": { "eq": 14 },
        "confirmed": { "eq": "skip" },
        "tag_id": { "in": [5, 6] }
      }
    }
  }
}
```

### Operators

| Operator | Matches a parent when | Parent with no child rows |
| -------- | --------------------- | ------------------------- |
| `any`    | at least one child row matches the inner filter | not matched |
| `none`   | no child row matches the inner filter | matched |
| `all`    | every child row matches the inner filter | matched |

- `none` is the same as `not` around `any`. Use it for "has not been ..." questions; it includes parents with no child rows.
- `all` follows the usual logic rule: a parent with no child rows has no failing row, so it matches. To require at least one child row as well, combine `all` with an `any` scope:

  ```json
  {
    "and": [
      { "verifications": { "any": {} } },
      { "verifications": { "all": { "confirmed": { "eq": "skip" } } } }
    ]
  }
  ```

### Rules

**Writing a scope**

- The key is the name of the child association: the same name used before the dot in the dotted notation (for example `verifications` in `verifications.creator_id`). The name is usually the table name. Taggings can use `taggings` or their table name, `audio_events_tags`. There is no prefix or suffix.
- `taggings` is also a field of audio events. It is a scope only when its value uses `any`, `none` or `all`; otherwise it filters the field.
- The scope object contains **exactly one** operator: `any`, `none` or `all`.
- A scope can go anywhere a field condition can: at the top level of the filter, inside `and`, `or` and `not`, and inside another scope (see [nested scopes](#nested-scopes)).

**The inner filter**

- The inner filter is a normal filter. All combiners (`and`, `or`, `not`) and comparison/subset operators work.
- An empty inner filter `{}` matches every child row:
  - `{"verifications": {"any": {}}}` matches events with at least one verification.
  - `{"verifications": {"none": {}}}` matches events with no verifications.
  - `{"verifications": {"all": {}}}` matches every event, including those with no verifications.
  - The operator is still required: `{"verifications": {}}` is invalid, as is a non-object inner filter such as `{"verifications": {"any": null}}`.
- Field names are the child's own fields, **without** the table prefix. Inside a `verifications` scope, `creator_id` means the verification's creator, not the audio event's creator.
- Conditions written side by side in the inner filter are combined with `and`, as everywhere else in the filter. They must all hold for the same child row.
- The inner filter can use the dotted notation for the child's own parent associations. For example, the tag of a tagging:

  ```json
  { "taggings": { "any": { "tags.text": { "eq": "koala" } } } }
  ```

**What is allowed**

- Scopes work only on **child** associations of the resource being filtered. Inside a scope, that resource is the scope's child: a `verifications` scope inside a `taggings` scope uses the tagging's verifications. These are rejected:
  - parent associations (use the dotted notation instead),
- Scopes can be nested at most **2** deep: a scope inside a scope is allowed, a scope inside that is not.

Note: take care. Associations that hop through more than one join table can be very expensive to compute. E.g. Using a `audio_recordings` scope
on a `projects` filter will need the audio recordings sub-query to join right up to the project table (which is 3 to 4 joins).

Breaking a rule returns a **400 Bad Request** with a message that explains the problem.

### Nested scopes

The inner filter of a scope can contain a scope on one of the child's own child associations. The nested scope tests only the child rows of the **enclosing scope's row**, not all the child rows of the parent.

For example, a tagging's verifications are the verifications for the same audio event **and the same tag**. Audio events that user 14 still needs to verify for tag 5 or 6:

```json
{
  "taggings": {
    "any": {
      "tag_id": { "in": [5, 6] },
      "verifications": {
        "none": {
          "creator_id": { "eq": 14 },
          "confirmed": { "not_eq": "skip" }
        }
      }
    }
  }
}
```

An event is returned while any of its taggings for tag 5 or 6 has no verification by user 14, other than a `skip`. The tag list is written once, because each verification is matched to its tagging's tag.

Compare this with a single `verifications` scope (the first of the [examples](#examples)). That excludes an event as soon as user 14 has verified it for either tag, even when the other tag is still unverified.

Each nested scope adds work for every row of the enclosing scope, so scopes can be nested at most 2 deep.

### Things to know

- **Each scope is independent.** Conditions outside a scope do not narrow the child rows inside it. If you filter audio events by tag and also want verifications only for those tags, repeat the tag condition inside the scope:

  ```json
  {
    "filter": {
      "and": [
        { "taggings": { "any": { "tag_id": { "in": [5, 6] } } } },
        { "verifications": { "none": { "tag_id": { "in": [5, 6] }, "creator_id": { "eq": 14 } } } }
      ]
    }
  }
  ```

  A [nested scope](#nested-scopes) is the exception: it only sees the child rows of the enclosing scope's row.

- **Two scopes can match different rows.** Two scopes on the same association, combined with `and`, may each match a different child row. That is useful (for example, "has a `correct` and has an `incorrect`"). To require one row to satisfy everything, put all the conditions in one scope.
- **Results are parents, not children.** A scope decides whether each parent is returned. It does not tell you which child rows matched.

### Examples

These all use `POST /audio_events/filter`. User 14 is the current user and tags 5 and 6 are the tags of interest.

Events user 14 has not verified, counting a `skip` as not verified:

```json
{
  "verifications": {
    "none": {
      "tag_id": { "in": [5, 6] },
      "creator_id": { "eq": 14 },
      "confirmed": { "not_eq": "skip" }
    }
  }
}
```

This excludes an event that user 14 has verified for one of the tags. To return events that still need verifying for either tag, use a [nested scope](#nested-scopes).

Events another user has verified as `incorrect`:

```json
{
  "verifications": {
    "any": {
      "tag_id": { "in": [5, 6] },
      "creator_id": { "not_eq": 14 },
      "confirmed": { "eq": "incorrect" }
    }
  }
}
```

Events with no verifications at all:

```json
{ "verifications": { "none": {} } }
```

Events where every verification is `correct`, and there is at least one:

```json
{
  "and": [
    { "verifications": { "any": {} } },
    { "verifications": { "all": { "confirmed": { "eq": "correct" } } } }
  ]
}
```

## Other examples

For `/projects/filter`, `/regions/filter` and `/sites/filter`) you can ask:

| Question | Filter |
|---|---|
| a) has audio recordings | `{ "audio_recordings": { "any": {} } }` |
| b) has audio events | `{ "audio_events": { "any": {} } }` |
| c) has events with a tag | `{ "taggings": { "any": { "tag_id": { "eq": 5 } } } }` or `{ "taggings": { "any": { "tags.text": { "eq": "koala" } } } }` |

## Deprecated: dotted notation on child associations

A dotted field that passes through a child association (for example `verifications.creator_id`) is **deprecated** and will be removed in a future version. This includes:

- paths that pass through a many-to-many relationship, such as `projects.id` on audio events (a site can belong to many projects),
- dotted fields in `filter`, `projection` and `sorting`,
- dotted fields inside a scope's inner filter. The path starts from the scope's child, so `tags.text` inside a `taggings` scope is fine: a tagging has one tag.

Deprecated fields still work for now, and the response includes a [warning](#warnings). It is easy to write a request that looks correct and silently returns the wrong results.

### What goes wrong

Each dotted condition on a child association is checked **on its own**: "does this parent have *some* child row matching *this one* condition?". Nothing ties the conditions together. That causes four problems.

1. **Conditions are not applied to the same row.**

   ```json
   {
     "and": [
       { "verifications.creator_id": { "eq": 14 } },
       { "verifications.confirmed": { "eq": "skip" } }
     ]
   }
   ```

   This reads as "a verification by user 14 that is a skip". It actually returns an event with a `correct` from user 14 and a `skip` from someone else, because each condition is satisfied by a different verification row.

2. **Other conditions do not narrow the child rows.** Filter events by tags 5 and 6, and add "not verified by user 14". An event that user 14 verified only for tag 9 is excluded, even though user 14 has not verified it for tag 5 or 6.

3. **"None" and "all" cannot be expressed.** `not` around a dotted condition negates that one condition only. There is no way to say "no child row matches all of these" or "every child row matches".

4. **Performance degrades quickly.** Each dotted condition becomes a separate subquery that joins the **whole** parent table to the child table, regardless of the other conditions in the filter. Every extra condition adds another full join, which gets slow on large tables. A scope instead checks only the child rows that belong to each parent.

### Projecting and sorting

- **Projecting** a child field, such as `"projection": { "only": ["id", "verifications.confirmed"] }`, returns each parent once per child row, and once with `null` values if it has no child rows. A page can then hold fewer distinct parents than the page size.
- **Sorting** by a child field has no single value per parent to sort by.

Instead, get the child rows from the child's own endpoint, for example `POST /verifications/filter` with `{ "audio_event_id": { "in": [...] } }`. Some resources also provide summary fields for their children. Audio events have `taggings`, `verification_ids`, `verification_count` and `verification_summary`. Request the ones that are not returned by default with `"projection": { "add": ["verification_summary"] }`.

### Warnings

When a request uses a deprecated dotted field, it still succeeds, and the response's `meta.warning` lists the deprecated fields:

```json
{
  "meta": {
    "status": 200,
    "message": "OK",
    "warning": "Filtering on one-to-many relationships is unpredictable and deprecated: `verifications.creator_id`, `verifications.confirmed`.",
    ...
  },
  "data": [...]
}
```

- There is one sentence for each kind of use: `Filtering on`, `Projecting` or `Sorting by`.
- `meta.warning` is left out when the request uses nothing deprecated.
- Every endpoint that accepts a filter request returns it, including the stats, group-by and report endpoints.

Clients should log or show this warning, so deprecated requests can be found before support is removed.

### Migrating

Rewrite each group of dotted conditions on one child association as a single scope.

| Dotted notation (deprecated) | Scope |
| ---------------------------- | ----- |
| `{ "verifications.creator_id": { "eq": 14 } }` | `{ "verifications": { "any": { "creator_id": { "eq": 14 } } } }` |
| `{ "not": { "verifications.creator_id": { "eq": 14 } } }` | `{ "verifications": { "none": { "creator_id": { "eq": 14 } } } }` |
| several `verifications.*` conditions in one `and` | one `verifications` scope containing all of them |
| `{ "tags.text": { "eq": "koala" } }` | `{ "taggings": { "any": { "tags.text": { "eq": "koala" } } } }` |

The first two rows give the same results as before. The third row changes the results: it fixes problem 1, because all the conditions now have to hold on the same verification.

The fourth row reaches a field through a child association: the scope goes on the child association, and the rest of the path is a dotted field inside it. When the path passes through two child associations, use a [nested scope](#nested-scopes). For example, audio recordings with a koala tag:

```json
{
  "audio_events": {
    "any": {
      "taggings": { "any": { "tags.text": { "eq": "koala" } } }
    }
  }
}
```

### Which fields are deprecated

| Resource | Deprecated dotted fields | Use instead |
| -------- | ------------------------ | ----------- |
| analysis jobs | `scripts.*` | no replacement yet |
| analysis job items | `audio_event_import_files.*` | `audio_event_import_files` scope |
| | `audio_event_imports.*` | `audio_event_import_files` scope with `audio_event_imports.*` inside |
| | `projects.*` | no replacement yet |
| audio events | `verifications.*`, `audio_event_comments.*` | scope of the same name |
| | `taggings.*`, `audio_events_tags.*` | `taggings` scope |
| | `tags.*` | `taggings` scope with `tags.*` inside |
| | `projects.*` | no replacement yet |
| audio event imports | `audio_event_import_files.*` | `audio_event_import_files` scope |
| | `audio_events.*` | `audio_event_import_files` scope with a nested `audio_events` scope |
| audio event import files | `audio_events.*` | `audio_events` scope |
| audio recordings | `audio_events.*`, `bookmarks.*` | scope of the same name |
| | `taggings.*`, `audio_events_tags.*` | `audio_events` scope with a nested `taggings` scope |
| | `tags.*` | `audio_events` scope with a nested `taggings` scope with `tags.*` inside |
| | `projects.*` | no replacement yet |
| datasets | `dataset_items.*` | `dataset_items` scope |
| | `audio_recordings.*` | `dataset_items` scope with `audio_recordings.*` inside |
| | `progress_events.*` | `dataset_items` scope with a nested `progress_events` scope |
| dataset items | `progress_events.*` | `progress_events` scope |
| harvests | `harvest_items.*` | `harvest_items` scope |
| projects | `permissions.*` | `permissions` scope |
| | `sites.*`, `saved_searches.*` | no replacement yet |
| questions | `responses.*` | `responses` scope |
| | `studies.*` | no replacement yet |
| saved searches | `projects.*` | no replacement yet |
| sites | `audio_recordings.*` | `audio_recordings` scope |
| | `projects.*` | no replacement yet |
| studies | `questions.*` | no replacement yet |
| tags | `audio_events_tags.*` | `audio_events_tags` scope |
| | `audio_events.*` | `audio_events_tags` scope with `audio_events.*` inside |
| taggings | `verifications.*` | `verifications` scope |
| verifications | `projects.*` | no replacement yet |

Fields marked "no replacement yet" pass through a many-to-many relationship, such as the link between projects and sites. They still work and still return a warning. Scopes for them are not available yet.