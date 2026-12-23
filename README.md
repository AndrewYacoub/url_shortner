# URL Shortener

A small URL-shortening service in Ruby and Sinatra. It encodes long URLs into 6-character base62 codes, decodes and redirects them, counts clicks, and supports optional expiry. It has no database: state lives in a JSON file. It is tested with RSpec and comes with Docker, Fly.io and Render configs.

**Stack:** Ruby 3 · Sinatra 3 · Puma · RSpec + rack-test · Docker · Fly.io / Render

## Features

- `POST /encode` returns a short code for a URL. The same URL returns the same code while it is unexpired.
- `GET /decode/:code` or `POST /decode` returns the original URL and click count.
- `GET /:code` sends a `302` redirect to the original URL and increments the click count.
- `expires_in_hours` is optional. Expired links return `410 Gone`.
- `GET /health` is a health check for the platform.

## Run it

```bash
bundle install
bundle exec puma -C config/puma.rb            # http://localhost:9292
bundle exec rspec --format documentation      # tests
```

Set `DATA_DIR` to store the JSON file on a mounted volume. `fly.toml` mounts `/app/data` this way.

## API

```bash
curl -s -X POST localhost:9292/encode \
  -H 'Content-Type: application/json' \
  -d '{"url":"https://example.com/a/very/long/path","expires_in_hours":24}'
# 201 {"short_code":"aZ3k9Q","short_url":"http://localhost:9292/aZ3k9Q", ...}

curl -s localhost:9292/decode/aZ3k9Q     # 200 JSON with original_url and click_count
curl -i localhost:9292/aZ3k9Q            # 302 Location: https://example.com/...
```

| Status | When |
|---|---|
| `400` | Missing URL, invalid JSON, or a short code that isn't alphanumeric |
| `404` | Unknown short code |
| `410` | Link has expired |
| `422` | URL isn't a valid `http(s)` URL, or is longer than 2048 characters |

## Design decisions

- **Input is validated at the edge.** Only `http` and `https` URLs up to 2048 characters are accepted, so `javascript:` and `file:` URLs and oversized payloads are rejected. Short codes must match `[a-zA-Z0-9]+` before any lookup.
- **Codes are random, not sequential.** 6 base62 characters give about 56 billion possibilities, so codes can't be guessed by counting up. The generator retries on collision.
- **Storage sits behind one module.** `Storage` is the only code that touches the file, so swapping in PostgreSQL or Redis means replacing one module, not the whole app.

## Known limitations and next steps

- **File writes aren't concurrency-safe.** Every write reads, modifies and rewrites the whole JSON file without a lock, so concurrent requests under Puma threads can lose updates (for example, click counts). This suits a demo or a single user. For real traffic I'd move to PostgreSQL with a unique index on `short_code` and atomic `UPDATE … SET click_count = click_count + 1`.
- **Lookups are O(n).** Each request loads and scans the whole file. A database index or a Redis hash makes them O(1).
- **Codes come from `Array#sample`, which isn't cryptographically random.** `SecureRandom.alphanumeric(6)` is the better choice if codes must be unpredictable.
- **Decode via GET changes data.** It increments the click count, so caches and crawlers will inflate counts. I'd count only on the redirect.
- **No rate limiting yet.** `rack-attack` throttling per IP is the next step, along with a blocklist or reputation check (e.g. Google Safe Browsing) so the service can't be used as an open redirect for phishing.
