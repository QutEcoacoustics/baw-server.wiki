# API: Capabilities [PROPOSAL]

Capabilities are a method for the server to define what actions are available to the current user.

The intention is to simply the logic required in client interfaces to make professional interfaces. Encoding complex business and security rules is hard enough to once in the server application but to make an effective user interface, those rules need to be reflected in the user interface. There are three options here:

1. Maintain dual implementations of business and security rules in the client and server applications (and adjust both every time a change is needed)
  - this method gets worse for every client implementation that follows
2. Expose all options in the client and error message when the action is invalid (terrible user experience)
3. Allow the server to list available actions that are valid at the time of the request

We currently have no real solution and thus by default are using option 1. As I am a lazy programmer and I have an increasing need to expose valid capabilities for interactive interfaces I want to start working on option 3.

## Implementation details

### Requesting capabilities

#### OPTIONS
Capabilities are theoretically supported by the HTTP `OPTIONS` verb. For any resource in the API a:

```
OPTIONS /some_resource
```

request should return a list of available HTTP verbs in the `Allow` header and a capabilities object (described below) in the payload.

**However**: Browser based API requests automatically send `OPTIONS` preflight requests to satisfy CORS security requirements. The wrinkle here is that CORS preflight requests are meant to **exclude user authentication** and thus most of our capabilities would not be able to determined.

#### GET

Instead, we will package capabilities into the `meta` object returned for ANY `GET` request (see the [[API: Spec]] document). This also has the advantage of reducing the number of HTTP requests required.

Capabilities are **not included by default** in the `meta` object and must be enabled with either an `include_capabilities` query string parameter or a `BAW-Include-Capabilities` HTTP header.

