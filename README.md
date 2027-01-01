![URL Shortener · Web performance](cover.png)

# URL Shortener

**Short links that stay fast when everyone clicks at once.** This project builds a link shortener, then measures what really keeps it quick under a rush of traffic.

## Why it matters

When a popular link's saved copy expires, every visitor can hit the database at the same moment. That is often when a site slows down. Here, the fixes are compared with numbers instead of guesses.

## What it does

- **Creates short links,** with a custom name or an expiry date if you want one.
- **Refuses unsafe links,** including ones dressed up to look like another site.
- **Survives a viral link.** Hundreds of clicks can share one database read.
- **Compares designs fairly.** Different approaches run on the same app under the same traffic.
- **Reports its own health,** with live speed and traffic figures.

## Results

One very popular link, 500 requests per second, with a saved copy that expires every second:

| | Before | After |
|---|---|---|
| Database reads in 15 seconds | 365 | **15** (95.9% fewer) |
| Time within which 99% of redirects finish | 70.0 ms | **45.6 ms** |

Under general traffic of 1,000 redirects per second:

| | Before | After |
|---|---|---|
| Database reads in 30 seconds | 29,947 | **13,618** (54.5% fewer) |
| Time within which 99% of redirects finish | 18.8 ms | **9.5 ms** |

All tests ran on one laptop. The first table shows the median of three runs with the database slowed on purpose; the second is one run each.

## Built with

TypeScript, Node.js, Fastify, PostgreSQL, Redis, Docker, k6, Prometheus and Grafana.

---

[More projects](https://github.com/eatncodee) · Source code is private.
