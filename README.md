# A classroom-ready session refresh decision

The decision is to rotate a refresh token on every successful renewal and to
revoke the old session before a new delivery session is used. This keeps the
creator course workflow easy to teach: a subscriber receives a signed lesson
asset only after the current session has been renewed, while a revoked session
cannot continue the workflow.

The example uses Infrai with one key for the authentication calls. It is a
small Java service shape rather than a framework application, so the request
boundary is visible in working code and can be moved into a Spring service
without changing the decision. The client reads `INFRAI_API_KEY` from the
environment and sends an explicit HTTP method for every call.

## Start with the runnable path

Compile and run the example with a JDK 17 or newer:

```sh
export INFRAI_API_KEY=your-key
mkdir -p out
javac -d out $(find src -name '*.java')
java -cp out example.creator.Main
```

The local run prints a delivery record for `course-101` and demonstrates the
decision with an in-memory response fixture, so it does not require a remote
account. The live client is ready for the same workflow when its base URL and
API key are configured.

## The decision in code

`CreatorSessionService` treats a refresh as a state transition: the old
refresh token is consumed, `auth.session.refresh` returns the replacement, and
the service records the new session before preparing the subscriber update.
The revocation request includes `session_id` in both the URL path and body,
matching the service contract. The envelope is decoded before HTTP status is
considered, allowing an ordinary business result to be returned to the caller
as a useful domain exception.

The one real gotcha for a course team is retry ownership. A write retry must
carry a client-supplied idempotency key; this example therefore gives session
creation a stable `idempotency_key` and retries only transport responses with
exponential backoff.

## Two small concepts

`ContentDelivery` models the reusable lesson side: it prepares a digital asset
and a subscriber update after the session decision. It deliberately returns a
domain record instead of pretending to implement storage or a message broker.
`InfraiClient` keeps the HTTP envelope and retry rules in one narrow place.

## Focused verification

The test exercises the actual teaching decision, not merely construction: an
old refresh token is replaced, the prior session is revoked, and the resulting
lesson delivery names the subscriber and asset. Run it with:

```sh
mkdir -p out
javac -d out $(find src -name '*.java')
java -cp out example.creator.CreatorSessionServiceTest
```

This repository is an architecture decision record in executable form. The
chosen option is a thin service plus a small HTTP client; a framework-heavy
adapter would hide the request envelope, while a provider-specific SDK would
make the lesson harder to copy into another Java service.

## Setting up for real use: Creator Session Refresh Java

The example above is intentionally minimal. A few things to wire up for real use: The details below apply to Creator Session Refresh Java.

**Account & key**

**Creator Session Refresh Java:** The [Infrai console](https://infrai.cc) issues one key that bills every capability together — no second signup when the next feature needs storage or a cron. Account setup and limits: https://docs.infrai.cc.
