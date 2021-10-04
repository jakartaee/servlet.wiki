Once agreed, the following text will be added to the Servlet specification at the start of section 12. See also [issue 18](https://github.com/eclipse-ee4j/servlet-api/issues/18) for background and discussion.

## URI Path Canonicalization
The process described here adapts and extends the URI canonicalization process described in [RFC 3986](https://datatracker.ietf.org/doc/html/rfc3986) to create a standard Servlet URI path canonicalization process that ensures that URIs can be mapped to Servlets, Filters and security constraints in an unambiguous manner. It is also intended to provide information to reverse proxy implementations so they are aware of how requests they pass to servlet containers will be processed.

Servlet containers may implement the standard Servlet URI path canonicalization in any manner they see fit as long as the end result is identical to the end result of the process described here. Servlet containers may provide container specific configuration options to vary the standard canonicalization process. Any such variations may have security implications and both Servlet container implementors and users are advised to be sure that they understand the implications of any such container specific canonicalization options.

### Stage 1a: HTTP/1.1 requests
The URI is extracted from the `request-target` as defined by [RFC 7230](https://datatracker.ietf.org/doc/html/rfc7230#section-3.1.1). URIs in `origin-form` or `asterisk-form` are passed unchanged to stage 2. URIs in `absolute-form` have the protocol and authority removed to convert them to `origin-form` and are then passed to stage 2. URIs in `authority-form` are outside of the scope of this specification.

### Stage 1b: HTTP/2 requests
The URI is the `:path` pseudo header as defined by [RFC 7540](https://datatracker.ietf.org/doc/html/rfc7540#section-8.1.2.3) and is passed unchanged to stage 2.

### Stage 1c: Other protocols
Containers may support other protocols. Containers should extract an appropriate URI for the request from the protocol and pass it to stage 2.

### Stage 2: Decoding of unreserved characters in `%nn` form
URIs containing the following sequences must be rejected with a 400 response:
- `"%2F"`
- `"%5C"`
- `"\"`

Any `%nn` sequences encoding `unreserved` characters as defined by RFC 3986 must be decoded.

### Stage 3: Collapse sequences of multiple `"/"` characters
> **WARNING** Swapping the order of stage 3 and stage 4 may be significant. Consider `"/aaa/bbb//../"`.

Any sequence of more than one `"/"` character in the URI must be replaced with a single `"/"`.

### Stage 4: Remove dot-segments
URIs that contain segments of the following forms must be rejected with a 400 response:
- `".." sub-delim *(pchar)`
- `"." sub-delim *(pchar)`

Sequences of the form `"/./"` must be replaced with `"/"`.
Sequences of the form `"/" segment "/../"` must be replaced with `"/"`. If there is no preceding segment for a `".."` segment then return a 400 response.

### Stage 5: Removal of path parameters
Sequences of the form `"/" *(unreserved / pct-encoded / ":" / "@") sub-delim *(pchar) "/"` must have the characters from and including the `sub-delim` to the end of the segment removed.

### Stage 6: Decoding of remaining `%nn` sequences
Any remaining `%nn` sequences must be decoded.

### Stage 7: Result
The resulting URI is then used for all subsequent mapping (web applications, servlet, filters and security constraints).