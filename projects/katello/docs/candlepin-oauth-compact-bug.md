# Candlepin OAuth signature bug: the `.compact` arg-marshalling defect

How a latent Katello HTTP-client bug produced `401 Invalid OAuth unit or secret`
against Candlepin 5, why it stayed dormant for years, and the correct fix.

Related: SAT-49343, CANDLEPIN-1269 (server-side), Katello PR #11835.

## Symptom

Creating a custom repository (or anything that adds content to a product) fails
with a Candlepin `401`:

```
Katello::Errors::CandlepinError: Invalid OAuth unit or secret
```

The failing request is:

```
POST /candlepin/owners/{owner}/products/{cp_id}/content/{content_id}?enabled=false
```

driven by `Actions::Katello::Product::ContentCreate` ->
`Candlepin::Product::ContentAdd` -> `Katello::Resources::Candlepin::Product.add_content`.

## Root cause (Katello side)

`add_content` intends a **bodyless** POST:

```ruby
self.post(join_path(path(owner_label, product_id), "content/#{content_id}?enabled=#{enabled}"),
          nil,                 # payload / body == empty on purpose
          self.default_headers)
```

That funnels into `Katello::HttpResource.issue_request`, which historically built
the RestClient argument list with:

```ruby
args = [method, payload, headers].compact
process_response(client.send(*args))
```

For `add_content`, `payload` is `nil`. `Array#compact` removes **every** nil,
including the intended-empty body. The array collapses and the values shift left:

```ruby
[:post, nil, default_headers].compact  # => [:post, default_headers]
client.post(default_headers)           # default_headers lands in the PAYLOAD slot
```

RestClient's signature is `post(payload, additional_headers = {})`. The first
positional arg is the **body**. So `default_headers` (a Hash) becomes the body.
RestClient serializes a Hash payload as url-encoded form data and forces
`Content-Type: application/x-www-form-urlencoded`.

Wire body actually sent (this is exactly the Candlepin DEBUG capture,
`content-length: 152`):

```
accept=application%2Fjson&accept-language=en&content-type=application%2Fjson&X-Correlation-ID=<uuid>&cp-user=foreman_admin
```

Those five fields are the `default_headers` hash
(`accept`, `accept-language`, `content-type`, `X-Correlation-ID`, `cp-user`)
that were supposed to be HTTP headers. They ended up in the body, and the real
headers went missing (notably `cp-user`, which tells Candlepin which user is acting).

Key point: **the body was never "filled" -- removing the nil misaligned the
positional args so the headers hash slid into the body slot.**

## Why it becomes a 401 (the OAuth link)

Katello signs a **bare, bodyless** request object (method + URL only; the body is
never handed to the OAuth signer). See `HttpResource.rest_client`:

```ruby
request = http_type.new(url)   # method + url (+ query string)
consumer.sign!(request)        # signs method + URL + oauth_* params, NOT the body
```

So Katello computes `oauth_body_hash` = SHA1 of the empty string
(`2jmj7l5rSw0yVb/vlWAYkK/YBwk=`) and a signature base string containing only the
query param `enabled=false` plus the `oauth_*` params.

OAuth 1.0a (RFC 5849) folds the request body into the signature base string
**only when `Content-Type: application/x-www-form-urlencoded`**. Because the
`.compact` bug forced exactly that content type, Candlepin parses the body as
OAuth parameters and folds them into its base string. Candlepin's base string
therefore includes `accept`, `accept-language`, `content-type`, `cp-user`,
`X-Correlation-ID` -- which Katello never signed.

Different base string -> different HMAC -> `net.oauth.OAuthProblemException:
signature_invalid` -> `401 Invalid OAuth unit or secret`
(from `org.candlepin.auth.OAuth`).

### Reading the Candlepin error log

The tell is the `oauth_signature_base_string` line. It contains the query param
(`enabled=false`, normalized out of the URI into the sorted param list, per RFC
5849 -- so the base URI part has no `?`), plus the five smuggled body fields that
should not be there. The request body appears in Candlepin's `LoggingFilter`
DEBUG dump after the `---` separator (body uses `k=v&k=v`; headers use `k: v`).

## Why it was dormant before Candlepin 5

The Katello client did not change. The `.compact` bug produced the same garbled,
form-urlencoded, bodyless-signed request on every Candlepin version. Whether it
becomes a 401 depends entirely on **whether Candlepin folds the form body into
the OAuth base string**:

- Pre-CP5 stack: the OAuth validator did not see the form params at auth time
  (stream not yet parsed / already consumed), so it did not fold them. Its base
  string matched Katello's bodyless one -> request authorized.
- CP5 (RESTEasy 7 / Jakarta EE 10): the pre-match auth filter + re-readable
  request wrapper (`TeeHttpServletRequest`, caches body in a `ByteArrayInputStream`)
  make the form params available, so it folds them per RFC 5849. Base string gains
  the five extra params -> mismatch -> 401.

CP5 did not introduce the bug -- it stopped hiding it by being more
spec-complete. (Exact pre/post folding mechanism reasoned from the CP5 stack, not
a line-by-line diff of both Candlepin versions.)

Also why nothing else broke: every normal Katello->Candlepin call sends a **JSON**
body (`application/json`), which OAuth never folds into the base string on any
version. Only the bodyless-POST-with-populated-headers corner produced
`x-www-form-urlencoded` and tripped the rule.

## The fix

The real distinction is **arity by HTTP verb**, not nil-ness:

- `get`/`head`/`delete` -> `(headers = {})`  (no body slot)
- `post`/`put`/`patch`  -> `(payload, headers = {})`

```ruby
bodyless_methods = [:get, :head, :delete]
args = bodyless_methods.include?(method) ? [method, headers || {}]
                                         : [method, payload, headers || {}]
```

This makes `add_content` a true bodyless POST: `body = nil`,
`Content-Type: application/json`, headers (incl. `cp-user`) sent as real headers.
Empty `oauth_body_hash` matches, no form params to fold, base strings match,
signature validates.

### Rejected alternatives (all empirically tested vs rest-client 2.1.0)

- **Just remove `.compact`** (`args = [method, payload, headers]`): fixes
  `add_content` but sends `[:get, nil, headers]` -> `client.get(nil, headers)` ->
  `ArgumentError: wrong number of arguments (given 2, expected 0..1)` for every
  GET/DELETE. `.compact` existed precisely to trim the arg count for bodyless
  verbs.
- **Pop only trailing nils**: in this codebase `headers` is essentially always a
  populated hash (last, non-nil), so the nil payload sits in the *middle* and the
  pop never fires -> `[:get, nil, headers]` -> same `ArgumentError`. This is Ian's
  "ping broke" failure.
- **`args << payload unless payload.nil?`**: semantically identical to `.compact`
  for a nil payload -> `[:post, headers]` -> reproduces the garbled body verbatim.
- **Naive arity ternary** `[:get,:head,:delete].include?(method) ? [method, headers] : ...`:
  correct for `add_content` and GET/DELETE *with* headers, but breaks **headerless**
  calls -- `get('/candlepin/status')` has `headers == nil` -> `[:get, nil]` ->
  `RestClient::Resource#get` does `(options[:headers] || {}).merge(nil)` ->
  `TypeError: no implicit conversion of nil into Hash`. `candlepin_ping.rb` calls
  `get('/candlepin/status')` with no headers, so this breaks the Candlepin ping.
  The winning version adds `headers || {}`.

## Debugging techniques used (reusable)

### Candlepin request-level DEBUG (headers + body + OAuth base string)

Candlepin 5 in a container logs to **stdout** via a logback `ConsoleAppender`
(no `/var/log/candlepin/candlepin.log`; stdout is also forwarded to
`/var/log/messages` tagged `candlepin[PID]:`). `org.candlepin.servlet.filter.
logging.LoggingFilter` is a servlet filter on `/*` that runs **before** auth and
wraps the request in a `TeeHttpServletRequest` (re-readable body). At `INFO` it
logs only `verb`/`uri`; at `DEBUG` it also dumps full headers + pretty body.

Enable global DEBUG (owner-scoped `logLevel` does NOT work -- the 401 happens in
auth before the owner is resolved, so MDC `org` is empty):

`logback.xml` is mounted read-only from a podman secret, so:

```bash
podman exec candlepin cat /var/lib/tomcat/webapps/candlepin/WEB-INF/classes/logback.xml > logback.debug.xml
sed -i 's|<logger name="org.candlepin" level="INFO"/>|<logger name="org.candlepin" level="DEBUG"/>|' logback.debug.xml
podman secret rm candlepin-logback-xml
podman secret create candlepin-logback-xml logback.debug.xml
systemctl restart candlepin.service   # required; secret only re-mounts on restart
```

Isolate one request (no truncatable file; use marker or request UUID):

```bash
UUID=$(grep 'LoggingFilter - Request:' /var/log/messages | tail -1 | grep -oP 'req=\K[0-9a-f-]+')
grep "req=$UUID" /var/log/messages | sed 's/^.*candlepin\[[0-9]*\]: //'
```

Revert: recreate the secret from the original logback.xml and restart.

### Katello-side outgoing capture

Add temp debug in `issue_request` right after `args` is built, logging
`args.map(&:class)`, the outgoing body, and outgoing headers -- shows directly
whether the headers hash landed in the body slot. Or, in a Rails console, alias
`RestClient::Request#execute` to capture `@payload`/`@headers` and `throw` before
sending (no real request hits Candlepin).

## References

- `app/lib/katello/http_resource.rb` -- `issue_request`, `rest_client` (signing)
- `app/lib/katello/resources/candlepin.rb` -- `CandlepinResource.default_headers`
- `app/lib/katello/resources/candlepin/product.rb` -- `add_content`
- `app/lib/katello/resources/candlepin/candlepin_ping.rb` -- headerless `get('/candlepin/status')`
- RFC 5849 section 3.4.1.3 (base string parameter sources)
