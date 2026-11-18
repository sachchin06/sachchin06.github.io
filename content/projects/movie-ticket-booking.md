---
title: "Movie Ticket Booking System"
company: "Personal project"
client: "Personal project"
role: "Built solo, with Claude Code as a coding assistant"
summary: "A cinema booking back end of five NestJS microservices, built so a seat can never be sold twice, even when many people try to book it at the same moment."
tags: ["TypeScript", "NestJS", "Microservices", "SQL Server", "TypeORM", "Redis", "RabbitMQ", "Jest", "GitHub Actions"]
status: "Core services working and tested; payment, notifications and guest UI on the roadmap"
links:
  repo: "https://github.com/sachchin06/moviebooking-backend"
# Optional images. Put files in content/projects/images/movie-ticket-booking/
# cover: ./images/movie-ticket-booking/cover.png
# coverAlt: "Describe the image"
screenshots: []
# screenshots:
#   - src: ./images/movie-ticket-booking/architecture.png
#     alt: "Describe what the screenshot shows"
#     caption: "Optional caption"
featured: true
order: 1
---

## Overview

A cinema booking back end built as five NestJS microservices in an npm-workspaces monorepo: identity, theatre, movie, show and booking. Theatre staff set up theatres, screens, seats, movies, shows and prices. Guests pick seats and hold them while they pay.

The services share one SQL Server database, with each table owned by one service. They call each other over authenticated internal REST, use Redis for seat locks and publish booking events to RabbitMQ.

The hard part is concurrency. Many guests can try to book the same seat at the same moment, through any instance, possibly while Redis is down, and the system must never sell that seat twice.

The five core services work and are tested. A payment service, a notification service and a guest UI are next on the public roadmap. The booking service already exposes and tests the internal endpoints a payment service will call.

## My role

Personal project, built solo, using Claude Code as a coding assistant. I audited the codebase, decided the design, reviewed every change, and directed the bug fixes, refactoring, testing, CI and documentation.

## What I built

- Built 5 services and 77 endpoints (57 public, 20 internal) over 14 SQL Server tables and 11 TypeORM migrations, with shared libraries for start-up, auth, service clients and data access.
- Made a filtered unique index on live seat holds (reserved or sold) the guarantee against double sales. With Redis switched off, integration tests show 20 simultaneous holds on one seat give exactly 1 winner, and 20 winners with the index removed.
- Added Redis seat locks as a fast path that fails open, with nonce-based ownership and a Lua compare-and-delete release, so a Redis outage costs speed, not correctness.
- Designed a booking state machine (holding, payment pending, confirmed, expired, failed, pending review) with every transition behind a row lock, so a cancel and a confirm can never overwrite each other.
- Reclaimed stale holds inside the hold transaction, so an expired seat can be booked straight away.
- Found and fixed an intermittent deadlock under overlapping requests by ordering seat-hold inserts by seat ID: from 2 failures in 120 concurrent requests to 0 in 540.
- Serialised show scheduling per screen with SQL Server's sp_getapplock, so two shows can't be booked into the same screen at the same time.
- Sent late payments to a review state, releasing their holds in the same transaction.
- Locked down the edges: internal routes behind an API key compared in constant time, public IDs encrypted with AES-256-GCM, the same login error and timing for unknown emails, a forced password change after temporary passwords, and cryptographically secure booking references.
- Wrote a schema migration that refuses to run on conflicting data, plus a separate repair command (dry run by default) that fixes only clear-cut cases and lists real double sales for manual review.
- Wrote 388 unit tests across seven packages and 16 integration tests against real SQL Server, Redis and RabbitMQ, including concurrency races, and used mutation checks to confirm the tests catch what they claim to.
- Set up GitHub Actions CI with lint, type checks, per-package coverage floors and the integration suite running on service containers.
- Documented it with a README, 10 architecture decision records, an architecture overview and a public roadmap in GitHub Issues.

## Design decisions

- **The database is the real guarantee.** Application checks and Redis locks can both be bypassed by a race, a bug or a second instance, so a database constraint is what stops double bookings.
- **Only live claims block a seat.** The unique index covers reserved and sold holds only, so expired and released holds never get in the way.
- **Redis fails open.** Locks are an optimisation. If Redis is down, bookings slow down, but correctness stays in the database.
- **One lock order everywhere.** Every writer locks in the same order (Redis by seat, bookings by ID, booking before holds, inserts by seat), so no deadlock cycle can form.
- **Fail closed on dependencies.** Only a 404 counts as "not found". Timeouts and errors return 503, so no check ever defaults to "allowed" when another service is down.
- **No silent outcomes for late payments.** They go to manual review rather than risking a double sale or quietly keeping someone's money.
- **Ready to split later.** One shared database with tables owned per service, and prices and seat codes copied into each booking, so the services can move to separate databases later.

## Outcome

- No double booking under concurrency: with Redis switched off, 20 simultaneous holds on one seat give 1 winner with the index and 20 without it.
- An intermittent deadlock gone: 0 failures in 540 concurrent requests after the fix.
- 388 unit and 16 integration tests, enforced in CI with coverage floors on every pull request.
- 10 architecture decision records and a public roadmap in GitHub Issues.
