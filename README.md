> **Moved.** This project now lives in [`hardening-labs/weir`](https://github.com/Unskilled0ne/hardening-labs/tree/main/weir) with its full history. This repository is archived.

# weir

**Rate limiting proven both ways in CI: a burst gets throttled on the limited endpoint and sails through on the open one.**

A weir regulates flow. This one is nginx `limit_req`: `/ok.txt` is rate-limited,
`/open.txt` is not. On every push a client fires a 20-request burst at each and
the test proves the limiter does its job in both directions.

```
burst of 20 → /ok.txt   (rate 1r/s, burst 4) ─► ~5×200 then 429  → THROTTLED
burst of 20 → /open.txt  (no limit)           ─► 20×200           → UNTHROTTLED
```

## How it works (and a real nginx gotcha)

The config ([`conf/default.conf`](conf/default.conf)) declares a
`limit_req_zone` keyed on the client address at `rate=1r/s` with `burst=4
nodelay`, and sets `limit_req_status 429`. The first few requests pass (one plus
the burst allowance); the rest are rejected with **429** until the bucket
refills.

> **Gotcha worth knowing:** the limited endpoint serves a **file**, not a
> `return 200`. `limit_req` runs in nginx's *preaccess* phase, but `return` fires
> earlier in the *rewrite* phase — so a `return 200` location is never rate
> limited at all. Serving from the content phase is what makes the limiter
> actually apply. This repo exists partly to make that failure mode visible.

## Run it

Requires Docker + the Compose plugin.

```bash
bash tests/run_ratelimit.sh
```

Expected tail:

```
 weir rate limiting: 5 passed, 0 failed
```

## Layout

```
conf/default.conf        nginx with a limited (/ok.txt) and an open (/open.txt) endpoint
www/                     the files both endpoints serve
docker-compose.yml       nginx on a private network, no host port
tests/run_ratelimit.sh   the two-way proof (burst throttled vs burst served)
.github/workflows/       CI: the rate-limit proof + shellcheck
```

## Limits (what this does and does not prove)

- **It asserts behaviour, not exact counts.** Rate limiting is time-sensitive;
  the test checks that the limited endpoint throttles *some* of a tight burst
  while still serving *some*, and that the open endpoint throttles none — robust
  assertions that do not flake on sub-second timing. (In practice the split is a
  clean 5 allowed / 15 throttled.)
- **Per-IP limiting is one layer.** Keying on `$binary_remote_addr` is defeated
  by a botnet or by a shared NAT/proxy (which it over-penalises). Production
  layers add per-API-key/token limits, upstream WAF/CDN rate limits, and
  concurrency limits (`limit_conn`).
- **`nodelay` shapes differently from queuing.** This config rejects excess
  immediately (good for APIs); dropping `nodelay` would instead delay requests
  to smooth them. The right choice is per workload.
- **It does not test refill/recovery timing** here, to stay deterministic; the
  bucket does refill at the configured rate.

## License

MIT — see [LICENSE](LICENSE).
