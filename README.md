# tmpb10-listener

A static reachability endpoint used for authorised security research.

It serves one thing and nothing else: a trivial HTTP 200 whose body is the two
characters `ok`. No redirect, no JSON, no JWT, no OIDC metadata, no branding,
and no content belonging to or resembling any third party.

Its only purpose is to answer immediately, so that a request made against it can
be distinguished from a request that never arrives.
