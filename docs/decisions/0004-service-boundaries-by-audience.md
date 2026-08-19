# 0004 — Split services by audience, not by domain module

## Context
The backend serves four distinct audiences (hotel managers, guests, experience
suppliers, internal operations) that each need different endpoints, different auth
rules, and change at a different pace.

## Decision
Run one service per audience, each with its own routes and its own deployable
lifecycle, rather than one monolith with role-based access control, or services split
by internal domain module (e.g. a "bookings service", a "payments service").

## Why
An audience-facing service can change its API surface for that audience's needs
without any risk of affecting another audience's contract — a new endpoint for the
supplier console can ship without touching, or even redeploying, the guest-facing
service. Splitting by internal module instead would have coupled unrelated audiences
to the same release cycle for no benefit, since almost every real feature here already
belongs to exactly one audience.

## Trade-off accepted
Shared logic (identity resolution, pricing, messaging isolation) has to live in a
common layer imported by all four services rather than duplicated — which is why that
shared domain layer, not any one service, is the part of the codebase treated as the
most stable and the most carefully changed.
