Trellis supports JWT Token-based Authentication

## JWT Authentication

[JWT Authentication](https://jwt.io) is a token-based authentication mechanism that consists of a set of claims about the user on whose behalf the request is being made. The request is digitally signed with a key, the public portion of which is known by the Trellis server. **This is the recommended way to authenticate users in Trellis.**

In order for Trellis to authenticate users with JWT, it needs to be able to derive a WebID for a user. The best way to do this is by providing a `webid` claim as per the [Solid WebID-OIDC specification](https://github.com/solid/webid-oidc-spec#deriving-webid-uri-from-id-token). Alternatively, a client can provide a [standard](https://www.iana.org/assignments/jwt/jwt.xhtml) `sub` claim with a URL identifying a user or a combination of `iss` (issuer) and `sub` (subject) to form a WebID. For example, the simplest token could consist of:

```javascript
{
    "webid": "http://example.com/username"
}
```

Or, this would produce the same WebID:

```javascript
{
    "sub": "username",
    "iss": "http://example.com/"
}
```

Other claims may be present, but they will be ignored by Trellis.

A JWT token appears in a header as:

```http
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ3ZWJpZCI6Imh0dHA6Ly9leGFtcGxlLmNvbS91c2VyIn0.YyVrlxXVQXFtg6euOl7I1GTMwdm7SiHcIZb6L0brBqI
```

The token consists of three Base64-encoded elements, each separated by a period (`.`). The first component is the JWT header, the second is the JSON claims and the third is a signature of the header and body. If the signature is not valid, the token will be rejected, and it is only possible to validate a signature with the secret key used to sign the token initially.

JWT authentication is configured in Trellis by defining a key and identifying whether that key has already been base64 encoded.

## Anonymous Authentication

Anonymous users may also interact with Trellis. Assuming that no `Authorization` header is sent in a request, the effective user will be `http://www.trellisldp.org/ns/trellis#AnonymousAgent`. If WebAC authorization is enabled, then one's ability to read from or write to the server will be dependent on the resource's WebAC configuration.
