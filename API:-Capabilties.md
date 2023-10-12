# API: Capabilities

**Consider this spec deprecated**

It has multiple flaws: https://github.com/QutEcoacoustics/baw-server/issues/561

It needs to be redesigned.

---


Capabilities are a method for the server to define what actions are available to the current user.

The intention is to simply the logic required in client applications to make professional user interfaces. Encoding complex business and security rules is hard enough to do once in the server application but to make an effective user interface, those rules need to be reflected in the user interface. There are three options here:

1. Maintain dual implementations of business and security rules in the client and server applications (and adjust both every time a change is needed)
  - this method gets worse for every new client implementation that follows
2. Expose all options in the client and present error messages to the user when the action is invalid (terrible user experience)
3. Allow the server to list available actions that are valid at the time of the request

We currently have no real solution and thus by default are using option 1. As I am a lazy programmer and I have an increasing need to expose valid capabilities for interactive interfaces I want to start working on option 3.

## Implementation details

### Requesting capabilities

#### ~~OPTIONS~~
Capabilities are theoretically supported by the HTTP `OPTIONS` verb. For any resource in the API a:

```
OPTIONS /some_resource
```

request should return a list of available HTTP verbs in the `Allow` header and a capabilities object (described below) in the payload.

**However**: Browser based API requests automatically send `OPTIONS` pre-flight requests to satisfy CORS security requirements. The wrinkle here is that CORS pre-flight requests are meant to [**exclude user credentials**](https://www.w3.org/TR/cors/#cross-origin-request-with-preflight-0) and thus without authentication, most of our capabilities would be indeterminable.

#### GET

Instead, we will package capabilities into the `meta` object returned for ANY `GET` request (see the [[API: Spec]] document). This also has the advantage of reducing the number of HTTP requests required.

Capabilities are **~~not~~ included by default** in the `meta` object ~~and must be enabled with either an `include_capabilities` query string parameter or a `BAW-Include-Capabilities` HTTP header~~. TODO: default inclusion or exclusion of capabilities in the meta header is going through a field trial.

### Capabilities Object Definition

In a `GET` (or a `#filter` `POST`) request, a capabilities object is inserted in the `meta` object as so:

```json
{
    "meta": {
        "status": 200,
        "message": "OK",
        "capabilities": { ... }
    },
    "data": []
}
```

The capabilities object itself is an object hash of _action names_ with metadata as in:

```json
{
  // standard
  "create": {
    "can": true
  },
  "update": {
    "can": false,
    "details": "You need to have created this resource to update it",
    "message": "forbidden"
  },
  "destroy": {
    "can": false,
    "details": "You do not have permission to delete this resource",
    "message": "method_not_allowed"
  },
  // non-standard (can vary by resource)
  "pause": {
    "can": false,
    "details": "Pausing is not yet implemented",
    "message": "not_implemented"
  },
  "resume": {
    "can": false,
    "details": "Pausing is not yet implemented",
    "message": "not_implemented"
  },
  "retry": {
    "can": false,
    "details": "The job must be completed before it can be retried",
    "message": "unprocessable_entity"
  }
}
```

#### Standard actions

The standard actions map to the standard RAILS controller actions of `create`, `update`, and `destroy` and are invoked with the appropriate HTTP verbs.

#### Non-standard actions

Several of our resources include state machines that allow transitions from one state to another on certain conditions. These can be exposed as actions too. We assume the appropriate HTTP verb for updates (`PUT` or `PATCH`) are used.

#### Fields

- `can`: Whether or not this action is currently allowed
- `details`: (optional if `can == true`) A short reason that can be shown to the user if an action is not available. In some UI patterns, it is useful to show unavailable actions rather than simply hiding them.
- ~~`message`: (optional if `can == true`, **[should implement?]**) A machine to machine tag indicating the broad categorical reason for the state of the `can` attribute.~~
  - message was not implemented in V1 of capabilities
  - e.g. `not_implemented`, `forbidden`, `unauthorized`, `precondition_failed`
