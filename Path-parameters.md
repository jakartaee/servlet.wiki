## RFC [1738](https://datatracker.ietf.org/doc/html/rfc1738) URL

Obsoleted by:
 - [4248](https://datatracker.ietf.org/doc/html/rfc4248) telnet (N/A)
 - [4266](https://datatracker.ietf.org/doc/html/rfc4266) gopher (N/A)


Updated by:
 - [1808](https://datatracker.ietf.org/doc/html/rfc1808) relative URI see below
 - [2368](https://datatracker.ietf.org/doc/html/rfc2368) mailto (N/A)
 - [2396](https://datatracker.ietf.org/doc/html/rfc2396) URI:generic  see below
 - [3986](https://datatracker.ietf.org/doc/html/rfc3986) URI:generic  see below (current)
 - [6196](https://datatracker.ietf.org/doc/html/rfc6196) mailto (N/A)
 - [6270](https://datatracker.ietf.org/doc/html/rfc6270) tn3270 (N/A)
 - [8089](https://datatracker.ietf.org/doc/html/rfc8089) file (N/A)
   
FTP URLs are [defined](https://datatracker.ietf.org/doc/html/rfc1738#section-3.2.2) as:

`<cwd1>/<cwd2>/.../<cwdN>/<name>;type=<typecode>`

No `"/../"` or `"/./"` sequences.

## RFC [1808](https://datatracker.ietf.org/doc/html/rfc1808) Relative URLs

Obsoleted by:
 - [3986](https://datatracker.ietf.org/doc/html/rfc3986) URI:generic  see below (current)

Updated by:
 - [2368](https://datatracker.ietf.org/doc/html/rfc2368) mailto (N/A)
 - [2396](https://datatracker.ietf.org/doc/html/rfc2396) URI:generic  see below

[2.1](https://datatracker.ietf.org/doc/html/rfc1808#section-2.1)

`<scheme>://<net_loc>/<path>;<params>?<query>#<fragment>`

[2.2](https://datatracker.ietf.org/doc/html/rfc1808#section-2.2)
```
params      = param *( ";" param )
param       = *( pchar | "/" )
```
[2.3](https://datatracker.ietf.org/doc/html/rfc1808#section-2.3)
>Similarly, RFC 1738 allows the reserved
character semicolon (";") within an http path segment, but does
not define its semantics; the correct semantics are as defined
by this document for &lt;params>.

[2.4.5](https://datatracker.ietf.org/doc/html/rfc1808#section-2.4.5).  Parsing the Parameters

>If the parse string contains a semicolon ";" character, then the
substring after the first (left-most) semicolon ";" and up to the end
of the parse string is the parameters (&lt;params>).  If the semicolon
is the last character, or no semicolon is present, then &lt;params> is
empty.  The matched substring, including the semicolon character, is
removed from the parse string before continuing.

[4](https://datatracker.ietf.org/doc/html/rfc1808#section-4)
Discusses removal of "/./" and "/../" when resolving relative URLs

>Parameters, regardless of their purpose, do not form a part of the
URL path and thus do not affect the resolving of relative paths.

[5](https://datatracker.ietf.org/doc/html/rfc1808#section-5)
Examples show base `http://a/b/c/d;p?q#f` and relative `g` resolving to `http://a/b/c/g` (drops parameter, query string and fragment)
   
## RFC 2396 URI:generic

Obsoleted by:
 - [3986](https://datatracker.ietf.org/doc/html/rfc3986) URI:generic  see below (current)
Updated by:
 - [2732](https://datatracker.ietf.org/doc/html/rfc2732) IPv6 in URLs (N/A)

[3](https://datatracker.ietf.org/doc/html/rfc2396#section-3)
`<scheme>://<authority><path>?<query>`

[3.3](https://datatracker.ietf.org/doc/html/rfc2396#section-3.3)
```
path          = [ abs_path | opaque_part ]
abs_path      = "/"  path_segments
path_segments = segment *( "/" segment )
segment       = *pchar *( ";" param )
param         = *pchar
```

>Each path segment may include a sequence of parameters, indicated by the semicolon ";" character. The parameters are not significant to the parsing of relative references.

[4](https://datatracker.ietf.org/doc/html/rfc2396#section-4)
> ...certain path components ("." and "..") have a special meaning when, and only when, interpreting a relative path.

[5](https://datatracker.ietf.org/doc/html/rfc2396#section-5)

Examples show base `http://a/b/c/d;p?q` and relative `g` resolving to `http://a/b/c/g` (drops parameter and query string)

Examples show base `http://a/b/c/d;p?q` and relative `g;x=1/./y` resolving to `http://a/b/c/g;x=1/y` (drops parameter and query string)



## RFC [3986](https://datatracker.ietf.org/doc/html/rfc3986) URI:generic (current)

Updated by:
 - [6874](https://datatracker.ietf.org/doc/html/rfc6874) IPv6 zone (N/A)
 - [7320](https://datatracker.ietf.org/doc/html/rfc7320) URI design obsoleted by [8820](https://datatracker.ietf.org/doc/html/rfc8820)
 - [8820](https://datatracker.ietf.org/doc/html/rfc8820) URI design N/A

[3.3](https://datatracker.ietf.org/doc/html/rfc3986#section-3.3)

"/../" and "/./" are no longer limited to relative URIs.

> URI producing applications
often use the reserved characters allowed in a segment to delimit
scheme-specific or dereference-handler-specific subcomponents.  For
example, the semicolon (";") and equals ("=") reserved characters are
often used to delimit parameters and parameter values applicable to
that segment.  The comma (",") reserved character is often used for
similar purposes.  For example, one URI producer might use a segment
such as "name;v=1.1" to indicate a reference to version 1.1 of
"name", whereas another might use a segment such as "name,1.1" to
indicate the same.  Parameter types may be defined by scheme-specific
semantics, but in most cases the syntax of a parameter is specific to
the implementation of the URI's dereferencing algorithm.

[5](https://datatracker.ietf.org/doc/html/rfc3986#section-5)

Examples show base `http://a/b/c/d;p?q` and relative `g` resolving to `http://a/b/c/g` (drops parameter and query string)

Examples show base `http://a/b/c/d;p?q` and relative `g;x=1/./y` resolving to `http://a/b/c/g;x=1/y` (drops parameter and query string)

[6.2.2.3](https://datatracker.ietf.org/doc/html/rfc3986#section-6.2.2.3)

>The complete path segments "." and ".." are intended only for use
within relative references (Section 4.1) and are removed as part of
the reference resolution process (Section 5.2).  However, some
deployed implementations incorrectly assume that reference resolution
is not necessary when the reference is already a URI and thus fail to
remove dot-segments when they occur in non-relative paths.  URI
normalizers should remove dot-segments by applying the
remove_dot_segments algorithm to the path, as described in
Section 5.2.4.