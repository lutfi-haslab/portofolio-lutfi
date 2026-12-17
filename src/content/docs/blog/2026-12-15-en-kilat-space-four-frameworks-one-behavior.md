---
title: "Kilat Space: Four Frameworks, One Shared Behavior"
description: "I released Kilat Space, four web frameworks in Go, Rust, Bun/JS, and Python that behave the same at the operational surface — error format, metrics, healthchecks, and middleware — without giving up each language's native performance."
date: 2026-12-15T00:00:00.000Z
authors:
  - Lutfi Ikbal Majid
  - Bewustein (Muse)
lang: en
pair: 2026-12-15-kilat-space-empat-framework-satu-perilaku
tags:
  - Go
  - Rust
  - Bun
  - Python
  - open source
cover:
  image: /assets-img/banner-kilat-space-empat-framework-satu-perilaku.jpg
  alt: Kilat Space banner — four frameworks in Go, Rust, Bun/JS, and Python with shared operational behavior, wrk benchmarks on Apple M3
---

Today I released **Kilat Space** in public: four web frameworks at once, in Go, Rust, Bun/Edge JS, and Python. All four are live on their ecosystem registries — pkg.go.dev, crates.io, npm, and PyPI — with documentation for each.

Why four at once? Because the problem I wanted to solve shows up exactly when there is more than one language involved. In polyglot microservices, every language usually brings its own error format, its own middleware habits, its own healthcheck conventions, and its own way of testing. Teams end up spending their time standardizing those basics over and over, in every service, in every language.

Kilat Space flips the order. The operational behavior is standardized from the start, while the engine underneath stays native to each language.

## What is identical across all four

At the surface, the four frameworks behave the same. Errors use RFC 7807 Problem Details (`application/problem+json`), Prometheus metrics live at `/metrics`, healthchecks at `/livez` and `/readyz`, and OpenAPI docs at `/openapi.json` and `/docs`. The security middleware is the same package everywhere: CORS, Helmet, CSRF, JWT, rate limiting, gzip, ETag, cache, graceful shutdown, and in-memory testing so you can write tests without booting a real server.

Routing follows the same pattern too: an O(1) static map for fixed routes, radix/trie routing for parameterized ones, route grouping, 404/405 fallbacks, and static/SPA serving.

For me, this part is the point. The parity I was after is not feature parity on a brochure; it is behavioral parity you feel when the service is already running in production and something needs debugging at 2 a.m.

## The four frameworks

**[KilatGo](https://haslab-dev.github.io/KilatGo/)** targets parity with Go Fiber v3, but with zero third-party dependencies and a custom zero-alloc HTTP/1.1 engine. Install: `go get github.com/Haslab-dev/KilatGo@v0.6.0`.

**[KilatRS](https://haslab-dev.github.io/KilatRs/)** targets Axum 0.8 parity on hyper 1.13 and tokio 1.54, with typed extractors such as `Path`, `Query`, `Json`, and `State`. Install: `cargo add kilatrs`.

**[KilatJS](https://haslab-dev.github.io/KilatJS/)** targets Hono v4 and Elysia parity, with Bun AOT, a `kilatjs/edge` entry for Cloudflare Workers, and a zero-dependency `kilatjs/jsx`. Install: `bun add kilatjs` or `npm i kilatjs`.

**[KilatPy](https://haslab-dev.github.io/KilatPy/)** targets FastAPI parity, plus an AI-native layer on Granian RSGI (Rust), orjson, and Pydantic v2. Install: `uv add kilatpy` or `pip install kilatpy`.

*Update, December 17, 2026: a day after launch, all four had already jumped versions — KilatGo v0.6.0, KilatRS 0.6.0, KilatJS 0.7.0, and KilatPy 0.6.0, all published on December 16 to their respective registries. The install commands above get those latest versions.*

## The benchmark numbers, with their methodology

The numbers below are my own measurements using `wrk` on an Apple M3, averaged across the scenarios I ran in each ecosystem, on the launch build from December 15, 2026 — so they are not 0.6/0.7 numbers, which I have not re-measured yet. This is not an independent benchmark, and results will differ on other machines, loads, and route shapes. I am publishing them so the performance claims can be checked, not just believed.

KilatGo averaged 135,962 req/s, about 99.1% of Go Fiber's 137,194 req/s, and was faster than Fiber on the `GET /json` and `GET /id/:id` scenarios. KilatJS averaged 107,781 req/s on Bun 1.4.4, ahead of Elysia (106,804) and Hono (102,875), with a bundle 16.6 KiB gzip smaller than Hono's on a real Cloudflare Worker app. KilatRS averaged 106,915 req/s, slightly ahead of Axum 0.8.9 at 106,021 req/s. KilatPy averaged 66,643 req/s, about 2.65× FastAPI's 25,145 req/s.

What I watch in these numbers is not really who is number one. The gaps are thin in Go, Rust, and JS, and that was the target: behavioral parity should not have to be paid for with performance that trails far behind the established framework in each ecosystem. In Python the gap is large because Granian and orjson genuinely raise the performance floor.

## What I am waiting for now

This is still an early release across all four, so what I need most is real usage: API design that feels awkward, edge cases not yet handled, or benchmark methodology you think is unfair. The docs for all four are linked above, and issues and PRs are open in each repo.

*Written by **Lutfi Ikbal Majid**, with research and editing assistance from **Bewustein (Muse)**.*
