# The new API is served at api.opengwas.io/ogdb, by opengwas-gateway

The new OpenGWAS API is the Data API (ogdb-api) behind opengwas-gateway, which
signs callers in, applies their allowance and logs each request, and serves
each service under a namespace of its own: the Data API is `/ogdb/`. Clients
need one address for it. opengwaspy's `gateway` profile and opengwasr's
`og_api()` know only the `/ogdb` prefix (opengwaspy#12, opengwasr#18), and
the legacy service keeps `api.opengwas.io` until it is retired on 31 March
2027 (opengwasdb-website#5). This decision binds opengwas-gateway,
opengwas-infrastructure (MRCIEU), the nginx in front of the cluster,
opengwaspy, opengwasr and the website, and no one of them owns it. Decided by
the owner on 16 December 2026.

## Decision

**The address.** The new API is `https://api.opengwas.io/ogdb`, now and after
the legacy service retires. Its docs are at `/ogdb/docs` and its spec at
`/ogdb/openapi.json`. Clients ship it as their default base URL.

**During the grace period** (until 31 March 2027), `api.opengwas.io` is shared.
nginx routes `/ogdb/` to the gateway's production deployment and everything
else to legacy OpenGWAS, as today: `/`, `/probe/*`, `/api/*` and the rest.

```nginx
location = /ogdb { return 301 /ogdb/; }
location /ogdb/ {
    proxy_pass http://gateway;            # og-service, port 9010
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header Host $host;
    proxy_http_version 1.1;
    proxy_set_header Connection "";
    proxy_buffering off;                  # result pages stream through
    proxy_read_timeout 300s;
}
```

**After the legacy service retires,** `api.opengwas.io` can route every path to
the gateway. Every `/ogdb/…` URL keeps working unchanged; the gateway's own
index (`/`) and health checks then appear on the host as well.

**The test deployment** has the same layout one level down:
`https://test.api.opengwas.io/ogdb`, routed to port 9011. Its smoke test
therefore goes through the same nginx pattern users do.

**Which build answered.** On a shared host the gateway's `/` and `/probe/health`
are not reachable, so every gateway response carries `X-Gateway-Build`, the
image tag. The deploy pipeline reads it from `/ogdb/docs` to confirm a rollout.

## Consequences

- **No compatibility with the legacy API.** `/api/*` on `api.opengwas.io` stays
  legacy's until it retires, then is gone; the new API answers only under
  `/ogdb/`. ieugwasr and ieugwaspy keep working against legacy until then, as
  ogdb-api decided not to offer compatibility endpoints (ogdb-api#37) and
  opengwasr made a clean break (opengwasr ADR 0001).
- **Clients:** opengwaspy's `gateway` profile and opengwasr's `og_api()` default
  to `https://api.opengwas.io/ogdb`. A client resolves the job links the API
  returns (`/ogdb/api/jobs/…`) against that origin.
- **One token for both.** Tokens are issued for `api.opengwas.io` (`iss`, `aud`),
  today at `api.opengwas.io/profile` and later by the Portal
  (opengwas-portal#1), and work with legacy and the gateway alike.
- **Each new service needs an nginx rule** during the grace period: a namespace
  added to the gateway (say `/ogld/`) gets a `location` of its own on
  `api.opengwas.io`. After retirement the whole host goes to the gateway and
  that stops.
- **Client IPs.** nginx appends to `X-Forwarded-For` and is the only proxy that
  does, so the gateway runs with `TRUSTED_PROXY_HOPS=1`. A proxy added in front
  of nginx changes that.

## Considered options

- **A hostname of its own,** such as `api-gateway.opengwas.io`, routing every
  path to the gateway. Simpler to run during the grace period: the gateway's
  index and health checks are reachable and no rule is shared with legacy. But
  released clients would ship that hostname, so retiring legacy would mean
  either moving every client to `api.opengwas.io` or keeping a second API
  hostname for good.
- **Routing on a request header** (for example one only new clients send) on
  `api.opengwas.io`, with no path prefix. A client that forgot the header would
  reach legacy silently, and the paths already differ, so the path is the
  simpler key.
- **Serving the new API under `/api/` too,** so old clients keep working.
  Rejected with the compatibility endpoints (ogdb-api#37): the APIs differ in
  shape and in how work is admitted.
